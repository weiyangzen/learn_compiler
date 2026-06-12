# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_coredump.c

## Purpose
`iosm_ipc_coredump.c` implements IOSM modem coredump list retrieval and coredump data collection for devlink regions. It sends RPSI coredump commands through the devlink channel and reads fixed-size chunks from the modem.

## Important APIs and Data Structures
The public functions are `ipc_coredump_collect()` and `ipc_coredump_get_list()`. The implementation uses `struct iosm_devlink`, `struct iosm_cd_table`, and coredump list entries from `iosm_ipc_coredump.h`. Constants include `MAX_CD_LIST_SIZE`, `MAX_DATA_SIZE`, and `MAX_SIZE_LEN`.

## Control Flow
`ipc_coredump_get_list()` allocates a list buffer, sends the supplied coredump command with `MAX_CD_LIST_SIZE`, reads a full coredump table, validates byte count, and for `rpsi_cmd_coredump_start` validates entry count and file sizes before storing each actual file size in `devlink->cd_file_info`. It emits devlink flash status notifications for filename and file size. `ipc_coredump_collect()` allocates a vmalloc region, sends `rpsi_cmd_coredump_get` for one entry, repeatedly reads up to `MAX_DATA_SIZE` while remaining bytes are positive, and returns the allocated snapshot buffer to the caller.

## Dependencies
It includes `linux/vmalloc.h` and `iosm_ipc_coredump.h`. It calls devlink-channel helpers declared elsewhere: `ipc_devlink_send_cmd()`, `ipc_imem_sys_devlink_read()`, and `devlink_flash_update_status_notify()`.

## Integration Points
`iosm_ipc_devlink.c` calls `ipc_coredump_get_list()` when initializing devlink/coredump regions and uses `ipc_coredump_collect()` as the devlink region snapshot callback path.

## Risks
`ipc_coredump_collect()` assumes `devlink->cd_file_info[entry].actual_size` has been populated and does not independently verify `entry` bounds. If a read returns zero bytes with no error, the loop would not make progress. `ipc_coredump_get_list()` jumps to common cleanup with `ret` potentially not set on some validation paths such as short byte count.

## Test/Build Signals
Build signals include devlink and IOSM devlink helper symbols resolving. Runtime validation should cover coredump start list retrieval, invalid entry count, oversized file rejection, partial read failure, per-region snapshot creation, and final coredump end command behavior through `iosm_ipc_devlink.c`.
