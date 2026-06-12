# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_devlink.c

## Purpose
`iosm_ipc_devlink.c` implements IOSM devlink integration for firmware flashing and modem coredump access. It registers a devlink instance, exposes an `erase_full_flash` runtime parameter, handles devlink flash updates for PSI/EBL/FLS images, creates coredump regions, opens the devlink IPC channel, and cleans everything up.

## Important APIs and Data Structures
Public APIs are `ipc_devlink_init()`, `ipc_devlink_deinit()`, and `ipc_devlink_send_cmd()`. Static data includes the coredump file list for `report.json`, `coredump.fcd`, `cdd.log`, `eeprom.bin`, `bootcore_trace.bin`, and `bootcore_prev_trace.bin`. Static devlink pieces include `iosm_devlink_params`, `devlink_flash_ops`, flash component parsing, and coredump region callbacks.

## Control Flow
Flash update validates a firmware header magic string and image size, allocates a modem response buffer, classifies image type as PSI/EBL/FLS, then calls the corresponding flash helper sequence and reports success/failure through devlink status notifications. Devlink init allocates devlink private state, copies device/PCIe/imem pointers, registers params, gets the flash/coredump channel config, opens the devlink channel, retrieves coredump list metadata, creates regions, and registers devlink. Coredump snapshot collection calls `ipc_coredump_collect()` for the selected region and sends a coredump-end command after the final region or on error. Deinit destroys regions, closes the channel, unregisters/unregisters params, and frees devlink.

## Dependencies
The file depends on `iosm_ipc_devlink.h`, `iosm_ipc_flash.h`, `iosm_ipc_coredump.h`, and `iosm_ipc_chnl_cfg.h`, plus kernel devlink and vmalloc APIs. It calls lower IOSM devlink channel operations such as `ipc_imem_sys_devlink_open()`, `ipc_imem_sys_devlink_close()`, and write/read helpers.

## Integration Points
`iosm_ipc_chnl_cfg.c` supplies the flash/coredump channel configuration. `iosm_ipc_coredump.c` supplies list and snapshot data handling. Flash helpers handle actual PSI/EBL/FLS transfer. Kconfig selects `NET_DEVLINK` for IOSM, making these APIs available.

## Risks
Firmware header validation trusts `params->fw->data` once size and magic pass; component length comparison uses the passed length against short string constants. Devlink init has multiple failure labels and must preserve cleanup ordering. Coredump region destruction assumes all region pointers are valid after successful creation. `ipc_devlink_send_cmd()` computes a simple XOR CRC over little-endian fields; protocol changes must match modem firmware.

## Test/Build Signals
Build signals include `NET_DEVLINK` availability, all flash/coredump/channel symbols resolving, and `CONFIG_IOSM` linking. Runtime validation should cover devlink param get/set, invalid firmware header rejection, PSI/EBL/FLS flashing status paths, channel open failure cleanup, coredump list validation, per-region snapshot creation, and deinit after partial init failures.
