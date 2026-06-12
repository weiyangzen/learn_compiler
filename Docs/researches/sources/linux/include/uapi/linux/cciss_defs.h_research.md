# Research: sources/linux/include/uapi/linux/cciss_defs.h

## Purpose
This header defines low-level command, status, addressing, and scatter-gather structures for the legacy HP/Compaq Smart Array `cciss` block driver ABI.

## Important APIs/data structures
Constants include `SENSEINFOBYTES`, command status codes such as `CMD_SUCCESS`, `CMD_TARGET_STATUS`, protocol/direction/task-attribute values, CDB sizes, and maximum scatter-gather descriptors. Structures include LUN address unions, request block fields, error information, scatter-gather entries, and command list layout used by cciss ioctls and driver interfaces.

## Control flow
The header describes command packets. User or driver code fills a command list with LUN, request CDB, transfer direction, scatter-gather descriptors, and error buffer; the controller/driver completes it with status and sense/error information.

## Dependencies
It includes `linux/types.h` for UAPI integer types.

## Integration points
`cciss_ioctl.h` builds on these definitions for user-visible pass-through and controller management ioctls. Legacy storage utilities use the same command packet layout to communicate with Smart Array controllers.

## Risks
The ABI targets legacy hardware and fixed controller expectations, so structure layout and endian assumptions are sensitive. Incorrect scatter-gather counts or direction flags can corrupt transfers. Some constants mirror SCSI/SAS meanings and must remain aligned with controller firmware.

## Test/build signals
Build checks should compile cciss management tools against both `cciss_defs.h` and `cciss_ioctl.h`. Runtime validation requires supported hardware or emulation and should issue safe inquiry/status commands before any write-capable operation.
