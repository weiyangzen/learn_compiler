# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_coredump.h

## Purpose
`iosm_ipc_coredump.h` defines IOSM coredump wire/table structures and declares coredump collection APIs used by the devlink integration.

## Important APIs and Data Structures
Constants include `MAX_CD_LIST_SIZE`, `MAX_DATA_SIZE`, and `MAX_SIZE_LEN`. `struct iosm_cd_list_entry` stores a little-endian file size and fixed filename field. `struct iosm_cd_list` stores a little-endian entry count and an array sized by `IOSM_NOF_CD_REGION`. `struct iosm_cd_table` wraps the list in a fixed-size buffer. The public APIs are `ipc_coredump_collect()` and `ipc_coredump_get_list()`.

## Control Flow
The header defines no runtime flow, but its structures describe the modem response parsed by `ipc_coredump_get_list()` and the region data read by `ipc_coredump_collect()`.

## Dependencies
It includes `iosm_ipc_devlink.h` for `struct iosm_devlink`, `IOSM_NOF_CD_REGION`, and related devlink/coredump metadata. It uses kernel fixed-width and endian types through included headers.

## Integration Points
`iosm_ipc_coredump.c` implements the declared functions. `iosm_ipc_devlink.c` uses those functions to populate devlink regions and collect snapshots. The `IOSM_NOF_CD_REGION` dependency means coredump list sizing must match devlink's region list.

## Risks
The filename array is fixed at 20 bytes and may not be NUL-terminated depending on modem data; implementation logging treats it as a C string. Structure layout is wire-facing, so alignment or field-size changes can break modem protocol parsing. The `MAX_CD_LIST_SIZE` buffer wrapper is larger than the structured list and is expected to match the modem read size exactly.

## Test/Build Signals
Build checks should ensure `IOSM_NOF_CD_REGION` is defined before use and structure sizes match expectations. Runtime validation should parse valid and invalid coredump lists, including maximum entries, zero entries, oversized files, and filenames near the fixed-length boundary.
