# Research: sources/linux/arch/mips/include/uapi/asm/socket.h

## Purpose
Supplies the MIPS socket UAPI constants for `SOL_SOCKET` and `SO_*` / `SCM_*` options, including the old-vs-new timestamp and timeout selector logic needed for time64-safe userspace interfaces.

## Important APIs/Data Structures
Key definitions are `SOL_SOCKET`, the long `SO_*` option namespace, `SCM_*` aliases, and the user-space-only `SO_TIMESTAMP`, `SO_TIMESTAMPNS`, `SO_TIMESTAMPING`, `SO_RCVTIMEO`, and `SO_SNDTIMEO` selection macros.

## Control Flow
The header declares the fixed option numbers, then conditionally maps user-visible aliases to either old or new time-based command IDs depending on word size and `time_t` width.

## Dependencies
Depends on `linux/posix_types.h`, `asm/sockios.h`, and libc type definitions such as `time_t` and `__kernel_long_t` when compiling for user space.

## Integration Points
Consumed by socket syscalls, network libraries, tracing tools, and any cross-ABI compatibility code that must choose the correct timeout or timestamp ioctl/setsockopt number for a given userspace ABI.

## Risks
Option numbers are ABI-stable. The conditional alias logic is especially sensitive because a wrong branch would not fail at compile time but would route applications to the wrong kernel command numbers.

## Test/Build Signals
Build signal is broad inclusion across networking headers. Runtime evidence comes from socket option tests, especially timestamping and timeout coverage across O32/N32/N64 and time32/time64 userlands.
