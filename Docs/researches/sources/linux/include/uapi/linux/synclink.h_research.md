# Research: sources/linux/include/uapi/linux/synclink.h

## Purpose
`synclink.h` defines the Microgate SyncLink serial adapter configuration ABI. As a UAPI file, its main purpose is to freeze numeric constants, structure layouts, and feature flags that user programs and kernel code must interpret identically.

## Important APIs/data structures
Key declarations include structs/enums `_MGSL_PARAMS, mgsl_icount, gpio_desc`; ioctl or command macros `MGSL_MAGIC_IOC, MGSL_IOCSPARAMS, MGSL_IOCGPARAMS, MGSL_IOCSTXIDLE, MGSL_IOCGTXIDLE, MGSL_IOCTXENABLE, MGSL_IOCRXENABLE, MGSL_IOCTXABORT, MGSL_IOCGSTATS, MGSL_IOCWAITEVENT, and 11 more`; and notable constants/attributes `SYNCLINK_H_VERSION, BIT0, BIT1, BIT2, BIT3, BIT4, BIT5, BIT6, BIT7, BIT8, BIT9, BIT10, BIT11, BIT12, and 170 more`.
The header exposes 185 preprocessor definitions, 3 named struct/union/enum references, and 0 enum entries or anonymous-enum constants detected from the file.

## Control flow
applications configure HDLC/SDLC/asynchronous protocol parameters, line encoding, clocking, loopback, idle behavior, GPIO, modem-signal event waits, and extended sync/control settings via MGSL_IOC* ioctls. The header itself has no executable control flow; it describes the data and command values that drive kernel dispatch in the relevant subsystem.

## Dependencies
Direct includes: <linux/types.h>. These are the only dependencies visible in the listed source file.

## Integration points
depends on linux/types.h and is used by SyncLink tty/network drivers and specialized WAN/serial applications. Downstream user-space tools should include this header through the exported kernel UAPI or libc packaging rather than copying numeric values locally.

## Risks
large legacy ioctl surface with bit masks for hardware lines and protocol modes; invalid combinations may be accepted by old tools but fail on particular cards. Because this is exported ABI, reserved fields, padding, command numbers, and enum values should be treated as stable and extended only in compatible ways.

## Test/build signals
Build signal is primarily header self-consistency: the file should preprocess with its direct includes, compile in both C and userspace UAPI contexts where applicable, and keep generated ioctl/netlink constants stable. Practical tests are subsystem-specific: compile a small userspace include test for `sources/linux/include/uapi/linux/synclink.h`, exercise representative ioctl/netlink/socket-option calls when hardware or kernel support exists, and verify that any struct-size changes are intentional ABI extensions.
