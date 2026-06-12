# Research: sources/linux/include/uapi/linux/psp-dbc.h

## Purpose
Defines AMD PSP Dynamic Boost Control userspace ioctls and payload structures.

## Important APIs/Data Structures
`struct dbc_user_nonce`, `struct dbc_user_setuid`, and `struct dbc_user_param` carry nonce, UID, and parameter commands. `DBCIOCNONCE`, `DBCIOCUID`, `DBCIOCPARAM`, return-code constants, and `enum dbc_cmd_msg` define the control ABI.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 3 ioctl-style command encodings. Representative structs: `dbc_user_nonce`, `dbc_user_setuid`, `dbc_user_param`. Representative enums: `dbc_cmd_msg`. Representative macros: `__PSP_DBC_USER_H__`, `DBC_NONCE_SIZE`, `DBC_SIG_SIZE`, `DBC_UID_SIZE`, `DBC_IOC_TYPE`, `DBCIOCNONCE`, `DBCIOCUID`, `DBCIOCPARAM`.

## Control Flow
Userspace performs a nonce exchange, sets identity, then gets or sets dynamic boost parameters such as frequency cap and SoC power limits through `DBCIOCPARAM`; the PSP driver relays commands to firmware and returns firmware status.

## Dependencies
Includes `linux/types.h` and `linux/ioctl.h`. Direct includes: `linux/types.h`. Include guard: `__PSP_DBC_USER_H__`. Representative ioctl commands: `DBCIOCNONCE`, `DBCIOCUID`, `DBCIOCPARAM`.

## Integration Points
Used by AMD platform management tools, PSP firmware drivers, and system tuning utilities that expose dynamic boost capabilities.

## Risks
Firmware return codes and parameter units are ABI. Nonce/UID sequencing is security-sensitive, and in/out fields must be copied and validated exactly.

## Test/Build Signals
Signals include PSP DBC driver build coverage, ioctl compile tests, invalid-command rejection, nonce sequencing tests, and firmware-backed get/set smoke tests on supported hardware.
