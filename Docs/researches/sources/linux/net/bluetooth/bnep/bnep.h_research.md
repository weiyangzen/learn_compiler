# Research: sources/linux/net/bluetooth/bnep/bnep.h

## Purpose
`bnep.h` defines BNEP wire constants, ioctl request structures, session state, and internal function prototypes shared by BNEP core, socket, and netdevice files.

## Important APIs/data structures
Important constants include BNEP packet/control types, service UUIDs, response codes, MTU/PSM settings, filter limits, and ioctl numbers. Wire structs include `bnep_setup_conn_req`, `bnep_set_filter_req`, `bnep_control_rsp`, and `bnep_ext_hdr`. User-control structs include `bnep_connadd_req`, `bnep_conndel_req`, `bnep_conninfo`, and `bnep_connlist_req`. Runtime state is `struct bnep_session`.

## Control flow
The header has no executable flow, but its structs drive the flow across the subsystem. `sock.c` receives ioctls into request structs and calls `core.c`; `core.c` uses wire structs and session state for BNEP frame processing; `netdev.c` uses the session's socket, filters, and device pointer for TX.

## Dependencies
It includes Linux types, CRC32, and Bluetooth core headers. `bnep_mc_hash()` depends on CRC32 and compresses an Ethernet multicast address into a 6-bit hash index.

## Integration points
Function prototypes connect `core.c`, `sock.c`, and `netdev.c`. The ioctl constants are the user/kernel ABI for BNEP setup and management. The module alias in `core.c` matches the Bluetooth protocol number used by `af_bluetooth.c`.

## Risks
Packed wire structs must match the BNEP specification. Ioctl structs are ABI-sensitive, including field sizes and `device[16]`. `struct bnep_session` stores both socket and netdevice pointers, so ownership is shared across the session thread and netdev callbacks.

## Test/build signals
Build success across BNEP files confirms shared prototypes and struct visibility. Runtime signals include successful `BNEPCONNADD`, `BNEPGETCONNLIST`, and correct filter request parsing.
