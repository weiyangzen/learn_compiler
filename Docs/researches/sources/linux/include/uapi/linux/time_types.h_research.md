# Research: sources/linux/include/uapi/linux/time_types.h

## Purpose
`time_types.h` defines the fixed-width kernel time structures for UAPI. As a UAPI file, its main purpose is to freeze numeric constants, structure layouts, and feature flags that user programs and kernel code must interpret identically.

## Important APIs/data structures
Key declarations include structs/enums `__kernel_timespec, __kernel_itimerspec, __kernel_old_timeval, __kernel_old_timespec, __kernel_old_itimerval, __kernel_sock_timeval`; ioctl or command macros `none declared in this header`; and notable constants/attributes `none declared in this header`.
The header exposes 1 preprocessor definitions, 6 named struct/union/enum references, and 0 enum entries or anonymous-enum constants detected from the file.

## Control flow
headers embed __kernel_timespec, __kernel_itimerspec, old timeval/timespec/itimerval, and __kernel_sock_timeval to represent nanosecond and microsecond time values across syscalls. The header itself has no executable control flow; it describes the data and command values that drive kernel dispatch in the relevant subsystem.

## Dependencies
Direct includes: <linux/types.h>. These are the only dependencies visible in the listed source file.

## Integration points
uses linux/types.h and is a dependency of taskstats.h and time.h. Downstream user-space tools should include this header through the exported kernel UAPI or libc packaging rather than copying numeric values locally.

## Risks
distinguishes y2038-safe 64-bit seconds from old timeval/timespec layouts; mixing them breaks compat behavior. Because this is exported ABI, reserved fields, padding, command numbers, and enum values should be treated as stable and extended only in compatible ways.

## Test/build signals
Build signal is primarily header self-consistency: the file should preprocess with its direct includes, compile in both C and userspace UAPI contexts where applicable, and keep generated ioctl/netlink constants stable. Practical tests are subsystem-specific: compile a small userspace include test for `sources/linux/include/uapi/linux/time_types.h`, exercise representative ioctl/netlink/socket-option calls when hardware or kernel support exists, and verify that any struct-size changes are intentional ABI extensions.
