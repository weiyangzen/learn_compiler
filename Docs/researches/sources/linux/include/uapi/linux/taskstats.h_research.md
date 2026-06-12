# Research: sources/linux/include/uapi/linux/taskstats.h

## Purpose
`taskstats.h` defines the per-task accounting generic-netlink ABI. As a UAPI file, its main purpose is to freeze numeric constants, structure layouts, and feature flags that user programs and kernel code must interpret identically.

## Important APIs/data structures
Key declarations include structs/enums `taskstats, __kernel_timespec`; ioctl or command macros `none declared in this header`; and notable constants/attributes `TASKSTATS_VERSION, TASKSTATS_HAS_IO_ACCOUNTING, TASKSTATS_CMD_MAX, TASKSTATS_TYPE_MAX, TASKSTATS_CMD_ATTR_MAX, TASKSTATS_GENL_NAME, TASKSTATS_GENL_VERSION`.
The header exposes 9 preprocessor definitions, 2 named struct/union/enum references, and 18 enum entries or anonymous-enum constants detected from the file.

## Control flow
clients send TASKSTATS_CMD_GET or CPU-mask registration commands; kernel replies with taskstats records and nested PID/TGID attribute groups carrying CPU, delay accounting, I/O, memory, and context-switch data. The header itself has no executable control flow; it describes the data and command values that drive kernel dispatch in the relevant subsystem.

## Dependencies
Direct includes: <linux/types.h>, <linux/time_types.h>. These are the only dependencies visible in the listed source file.

## Integration points
uses linux/types.h and linux/time_types.h; advertised through TASKSTATS_GENL_NAME and version for generic netlink. Downstream user-space tools should include this header through the exported kernel UAPI or libc packaging rather than copying numeric values locally.

## Risks
TASKSTATS_VERSION gates field interpretation; consumers must parse attributes by type and tolerate newer struct fields while respecting fixed TS_COMM_LEN. Because this is exported ABI, reserved fields, padding, command numbers, and enum values should be treated as stable and extended only in compatible ways.

## Test/build signals
Build signal is primarily header self-consistency: the file should preprocess with its direct includes, compile in both C and userspace UAPI contexts where applicable, and keep generated ioctl/netlink constants stable. Practical tests are subsystem-specific: compile a small userspace include test for `sources/linux/include/uapi/linux/taskstats.h`, exercise representative ioctl/netlink/socket-option calls when hardware or kernel support exists, and verify that any struct-size changes are intentional ABI extensions.
