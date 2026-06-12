# Research: sources/linux/include/uapi/video/sisfb.h

## Purpose
This UAPI header defines ioctl and flag contracts for the legacy SiS framebuffer driver, including video bridge status, display modes, TV standards, locking, and memory requests.

## Important APIs/Data Structures
It defines many display flags for CRT1/CRT2, LCD, TV, VGA, bridge chips, TV standards/interfaces, display modes, and command statuses. `sisfb_info`, `sisfb_cmd`, and `sis_memreq` are the main userspace structs. Ioctls include `SISFB_GET_INFO`, `GET_VBRSTATUS`, automaximize controls, TV position offset controls, `SISFB_COMMAND`, and lock operations, plus old ioctl aliases.

## Control Flow
Userspace queries driver info/status, optionally changes automaximize or TV offsets, and sends command blocks such as `SISFB_CMD_SWITCHCRT1` through `SISFB_COMMAND`.

## Dependencies
It depends on Linux UAPI integer types and ioctl macro definitions from the exported include environment.

## Integration Points
It integrates with the `sisfb` framebuffer driver and legacy SiS display utilities.

## Risks
Legacy ioctl aliases and packed expectations must remain compatible. Many bit flags overlap historical hardware meanings, so validation must preserve old behavior while rejecting invalid command arguments.

## Test/Build Signals
Signals include successful framebuffer utility compilation, valid `SISFB_ID` info exchange, and expected ioctl return/error codes for bridge status and display switching.
