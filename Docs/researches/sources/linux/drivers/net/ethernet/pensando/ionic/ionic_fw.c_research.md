# Research: sources/linux/drivers/net/ethernet/pensando/ionic/ionic_fw.c

## Purpose
`ionic_fw.c` implements firmware flashing for Ionic devices through devlink flash update. It downloads firmware image chunks through the device command data window, starts install and activation operations, waits for asynchronous firmware status completion, and reports progress/errors to devlink.

## Important APIs/Data Structures
`IONIC_FW_INSTALL_TIMEOUT`, `IONIC_FW_SELECT_TIMEOUT`, and `IONIC_FW_INTERVAL_FRACTION` define long-running operation behavior and progress cadence. Static command builders are `ionic_dev_cmd_firmware_download()`, `ionic_dev_cmd_firmware_install()`, and `ionic_dev_cmd_firmware_activate()`. `ionic_fw_status_long_wait()` polls firmware-control status operations. The exported implementation entry point is `ionic_firmware_update(struct ionic_lif *lif, const struct firmware *fw, struct netlink_ext_ack *extack)`.

## Control Flow
Firmware update starts by notifying devlink that flashing is being prepared and validating that devcmd registers exist. It uses the devcmd register data area size as the chunk size, loops over the firmware blob, copies each chunk to MMIO data space under `dev_cmd_lock`, issues `IONIC_CMD_FW_DOWNLOAD`, waits for completion, and emits periodic devlink download progress. After download, it starts an async install command, reads the selected firmware slot from the devcmd completion, and polls install status until success, failure, or the 25-minute timeout. It then starts async activation for that slot and polls activation status with a shorter timeout. Final devlink status is `"Flash done"` or `"Flash failed"`.

## Dependencies
The file depends on Linux firmware blobs, devlink flash status/extack APIs, jiffies sleeps/timing, Ionic devcmd helpers from `ionic_dev.c`, LIF/netdev state, firmware command opcodes from `ionic_if.h`, and serialized access through `ionic->dev_cmd_lock`.

## Integration Points
`ionic_devlink.c` calls `ionic_firmware_update()` from its `.flash_update` devlink op. The PCI/LIF probe path must have initialized `ionic->idev.dev_cmd_regs` and the netdev before flashing is possible. User-visible errors are returned through `netlink_ext_ack` and devlink status notifications.

## Risks
Firmware flashing is long-running and uses the shared devcmd path; it can block other firmware operations for repeated command windows. The code assumes firmware can safely accept chunks at `offsetof(union ionic_dev_cmd_regs, data)` and that chunk size equals the MMIO data window. Install may take up to 25 minutes, so timeout behavior and user feedback matter. Failures after install starts may leave firmware in a partially updated state requiring external recovery. Flashing while the device is resetting or unavailable depends on devcmd register checks and lower-level waits.

## Test/Build Signals
Build signals include `ionic_firmware_update()` resolving for devlink and firmware-control opcodes present in the ABI header. Runtime tests should cover successful flash, segment download failure, install timeout, activation timeout, extack messages, progress notifications, and behavior when `dev_cmd_regs` is absent or firmware reset occurs during flashing.
