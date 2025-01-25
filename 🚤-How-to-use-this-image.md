> [!NOTE]
> This image is confirmed to work on Unraid, Proxmox
>
> This image will **not** run on WSL2 because of permissions issues.
>
> This image will **not** run on ARM hosts.

### Prerequisites
- An SPT backend server running somewhere reachable by your docker host. Best if running on the same host.
  - You can use my other docker image for running SPT server + Fika: [fika-spt-server-docker](https://github.com/zhliau/fika-spt-server-docker)
- A host with a CPU capable of running EFT+SPT Client (**the actual game itself**). This will be a disaster running on something underpowered like a Pi since the headless client will host the raid and run all of the AI and raid logic.
- A directory on your host containing a **working copy of the FIKA SPT Client**.
  - This is the folder including the `BepInEx` folder with all your plugins, and the `EscapeFromTarkov.exe` binary. This copy must have been run at least once to be considered working. You can copy your working install from wherever you normally run your Fika client.
- The `Fika.Dedicated.dll` plugin file in the FIKA SPT Client's `BepInEx/plugins` folder.


## Steps
### 1. **Prepare a Dedicated Client Installation**

   - **Copy SPT Installation**: Locate your existing SPT installation folder (where you play SPTarkov + Fika) and create a copy of it in another location. This will serve as the dedicated client's installation. For example, if your SPT install is at `D:\Games\SPT3.9`, copy it to `D:\Games\SPT3.9Dedicated`. Or install a fresh SPT + Fika installation in a different directory.

### 2. **Install Fika Dedicated Client Plugin**

   - **Download Fika Dedicated Plugin**: Download the `Fika.Dedicated.dll` plugin from the [Fika Dedicated Releases](https://github.com/project-fika/Fika-Dedicated/releases).

   - **Install the Plugin**: Place the `Fika.Dedicated.dll` plugin into the dedicated client's `BepInEx/plugins` folder.

   - **Ensure Fika Core Plugin is Installed**: Verify that the `Fika.Core.dll` plugin is also present in the dedicated client's `BepInEx/plugins` folder.

### 3. **Generate the Dedicated Client Profile and Launch Script**

   - **Stop the SPT Server**: If your SPT + Fika server is running, close it.

   - **Edit Fika Configuration**: Open the `fika.jsonc` file located at `<SPT server folder>/user/mods/fika-server/assets/configs/fika.jsonc` in a text editor.

     - Find the `"dedicated"` section and set `"amount"` to `1`:

       ```jsonc
       "dedicated": {
           "profiles": {
               "amount": 1 // the amount of dedicated profiles to generate automatically
           },
           "scripts": {
               "generate": true, // generate the launch script
               "forceIp": "" // set to your dedicated client's IP address if needed
           }
       }
       ```

   - **Start the SPT Server**: Launch the SPT + Fika server (e.g. `SPT.Server.exe` or `fika-spt-server-docker` container) and wait until it fully loads. It should generate the dedicated client profile and launch script. Look for a message like `Created 1 dedicated client profiles!` in the server logs.

   - **Retrieve Profile ID**: The profile ID is the filename (excluding the `.json` extension) of the profile generated in the server's `user/profiles` directory. For example, if the profile is named `670c0b1a00014a7192a983f9.json`, the profile ID is `670c0b1a00014a7192a983f9`.

### 4. **Configure the Dedicated Client**

   - **Edit Fika Core Configuration**: Open the `com.fika.core.cfg` file located in the dedicated client's `BepInEx/config/` directory.

     - Update values for `Force Bind IP` and/or `Force IP`. It might be sufficient to set `Force Bind IP` to `Disabled`, and to set `Force IP` to the IP of the host interface.
       If you are running a VPN, then this is your VPN IP.

       ```
       ## Force Bind IP
       # Set to Disabled
       Force Bind IP = Disabled

       ## Force IP
       # Set to the IP address of your host interface (e.g., your LAN IP or VPN IP)
       Force IP = your.host.interface.ip
       ```

### 5. **Run the Docker Image**

   - **Mount the Fika Client Directory**: Ensure that your dedicated client installation directory is mounted to `/opt/tarkov` in the container. If you are running the dedicated client on a server, you will need to copy and transfer the dedicated client installation to the server (~40GB).

   - **Set Environment Variables**: When running the docker image, set the following environment variables:

     - `PROFILE_ID` to the profile ID obtained in step 3.

     - `SERVER_URL` to your server's URL or IP address.

     - `SERVER_PORT` to your server's port (usually `6969`).

     - Optionally, set `USE_MODSYNC` to `true` if you are using [Corter-ModSync](https://github.com/c-orter/modsync/) for plugin synchronization.

   - **Run the Docker Container**:

     ```shell
     docker run --name fika_dedicated \
       -v /path/to/fika:/opt/tarkov \
       -e PROFILE_ID=blah \
       -e SERVER_URL=your.spt.server.ip \
       -e SERVER_PORT=6969 \
       -p 25565:25565/udp \
       ghcr.io/zhliau/fika-headless-docker:latest
     ```

     With docker-compose file:
     ```yaml
     services:
       fika_dedicated:
         image: ghcr.io/zhliau/fika-headless-docker:latest
         container_name: fika_dedi
         volumes:
           - /host/path/to/fika:/opt/tarkov
         environment:
           - PROFILE_ID=adadadadadadaadadadad
           - SERVER_URL=your.spt.server.ip
           - SERVER_PORT=6969
           - USE_MODSYNC=true # If you want to use modsync on this dedicated client
         ports:
           - 25565:25565/udp
     ```

     If you are running the SPT server as a service in the same docker-compose stack, you can make use of docker-compose's network DNS to resolve the SPT server from the dedicated client:

     ```yaml
     services:
       fika:
         # See https://github.com/zhliau/fika-spt-server-docker
         image: ghcr.io/zhliau/fika-spt-server-docker:latest
         volumes:
           - /host/path/to/serverfiles:/opt/server
         ports:
           - 6969:6969
       fika_dedicated:
         image: ghcr.io/zhliau/fika-headless-docker:latest
         # ...
         environment:
           # ...
           # Use service DNS name instead of IP
           - SERVER_URL=fika
           - SERVER_PORT=6969
         # ...
     ```

### 6. **Verify the Dedicated Client is Running**

   - **Check Server Logs**: Look for messages in the server logs indicating that the dedicated client has connected. Note that this may take a few minutes to happen (~5 minutes).

   - **Start a Raid Using Dedicated Host**:

     - Launch your SPT + Fika client, log in, and go to the raid selection screen.

     - Click on `Host Raid` and ensure that the `Use Dedicated Host` option is available (not greyed out).

     - Proceed to host a raid using the dedicated client.

## Corter-Modsync support
This image supports the unique plugin updater process that [Corter-ModSync](https://github.com/c-orter/modsync/) employs to update client plugins.
To enable support:
- Copy the `Fika.Dedicated.dll` plugin file into the **server's BepInEx directory** (the directory that modsync treats as the source of truth).
- **(IMPORTANT)** Ensure you have `"BepInEx/plugins/Fika.Dedicated.dll"` in the `commonModExclusions` list in the ModSync server configuration. It should already be there by default.
  This is to ensure that ModSync does not push the Dedicated plugin to clients nor delete it from the container, especially if you are enforcing the `BepInEx/plugins` path on all connecting clients
- Set the `USE_MODSYNC` env var to `true` when starting the container.

The start script will then:
- Start Xvfb in the background to make it available to all running container processes
- Anticipate that ModSync may close the dedicated client for an update
- On client plugin update, the script will restart the dedicated client.

> [!NOTE]
> Enabling `USE_MODSYNC` does NOT mean that the dedicated client will periodically restart to check for updates to plugins. If you wish to do this, you must build it
> via a periodic restarter script or a cron job. You can mount the docker socket into a `docker:cli` image and run a simple bash while loop or something.
> See the example docker-compose.yml in this repo for details

## Wine Synchronization Methods
This image supports enabling esync, fsync, and ntsync alternative synchronization methods with Wine. These methods can potentially improve performance in the dedicated client.
To enable them, set one of either `NTSYNC`, `FSYNC`, or `ESYNC` environment variables to `true`. If none of these env vars are set, this image will fall back to the default wineserver based sync.
### `NTSYNC`
Kernel level implementation of Windows NT synchronization primitives. The latest and potentially highest performing sync method. Takes precedence over all other sync methods.

- Requires `ntsync` support in the host kernel. Make sure you have ntsync support either by installing a kernel module (on Arch there is a kernel module for it `pacman -S ntsync-dkms`) or using a kernel compiled with ntsync.
- Mount the `/dev/ntsync` device in the container
- Set the `NTSYNC` env var to `true` in the container
When you start the container, watch the `wine.log` in the client directory. You will see the line `wine: using fast synchronization` if you are successfully using ntsync.

```yaml
services:
  fika_dedicated:
    image: ghcr.io/zhliau/fika-headless-docker:latest
    # ...
    environment:
      # ...
      - NTSYNC=true
    devices:
      - /dev/ntsync:/dev/ntsync
```

### `FSYNC`
Futex based sychronization. Takes precedence over ESYNC.

Requires linux kernel version >= 5.16. Check compatibility via kernel syscall availability with `cat /proc/kallsyms | grep futex_waitv`.

### `ESYNC`
Eventfd based synchronization.

Check compatibility by `ulimit -Hn`. If this value is less than `524288`, you need to increase your system's process file descriptor limit. See this [troubleshooting tip](#im-using-esync-but-my-client-crashes).