# Research: sources/linux/drivers/net/ethernet/amd/pds_core/fw.c

## Purpose
`fw.c` implements devlink-driven firmware update for `pds_core`. It downloads the firmware image into the device command data window in chunks, starts asynchronous firmware install and activation operations, polls their status, and reports progress through devlink flash notifications.

## Important APIs/Data Structures
The public API is `pdsc_firmware_update()`. Internal helpers are `pdsc_devcmd_fw_download_locked()`, `pdsc_devcmd_fw_install()`, `pdsc_devcmd_fw_activate()`, and `pdsc_fw_status_long_wait()`. Important data structures are `struct pdsc`, `struct firmware`, `struct devlink`, `union pds_core_dev_cmd`, `union pds_core_dev_comp`, and `struct netlink_ext_ack`.

## Control Flow
`pdsc_firmware_update()` first verifies command registers are mapped, gets the devlink instance, announces preparation, and sets the chunk size to the size of `cmd_regs->data`. It loops over the firmware blob, periodically sending devlink "Downloading" progress, copying each segment into MMIO command data under `devcmd_lock`, and issuing `PDS_CORE_CMD_FW_DOWNLOAD` with offset, data-window address, and length.

After download, it announces install timeout, starts `PDS_CORE_FW_INSTALL_ASYNC`, and polls `PDS_CORE_FW_INSTALL_STATUS` until success, failure, or the long install timeout. It then starts activation of the returned slot with `PDS_CORE_FW_ACTIVATE_ASYNC`, polls `PDS_CORE_FW_ACTIVATE_STATUS`, and sends final "Flash done" or "Flash failed" status.

## Dependencies
The file depends on `core.h`, `pdsc_devcmd()` and `pdsc_devcmd_locked()` from `dev.c`, devlink flash progress APIs, firmware blobs provided by devlink, MMIO command register layout, and PDS firmware control opcodes.

## Integration Points
`devlink.c` calls `pdsc_firmware_update()` from `pdsc_dl_flash_update()`. The same device-command lock is shared with identify and devlink info paths. Health recovery from `core.c` may be triggered indirectly if devcmds fail due to firmware or PCI loss.

## Risks
The firmware update path relies on a small MMIO data window and repeated synchronous commands; interruption or firmware death mid-download returns failure but may leave device-side partial state. Install timeout is intentionally large for worst-case CPLD updates. The status wait treats `-EAGAIN` and `-ETIMEDOUT` as in-progress until the outer timeout, so bad firmware behavior can hold devlink flash for a long time. Extack messages are coarse and mostly distinguish segment, install, select, and wait failures.

## Test/Build Signals
Build signals include command union field compatibility and devlink flash APIs. Runtime signals include devlink flash progress notifications for Preparing, Downloading, Installing, Selecting, and final status; successful firmware slot logging; and correct failure extack text when segment download, install start, activation start, or long wait fails.
