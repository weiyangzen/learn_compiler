# Research: sources/linux/arch/mips/include/uapi/asm/sockios.h

## Purpose
Defines the MIPS socket ioctl command numbers used with `ioctl(2)` for ownership, process-group, and timestamp queries.

## Important APIs/Data Structures
Important constants are `FIOGETOWN`, `FIOSETOWN`, `SIOCATMARK`, `SIOCSPGRP`, `SIOCGPGRP`, `SIOCGSTAMP_OLD`, and `SIOCGSTAMPNS_OLD`.

## Control Flow
This is a compact constant-definition header: it imports ioctl encoding helpers and assigns the socket-specific request numbers that the rest of the networking stack interprets.

## Dependencies
Depends on `asm/ioctl.h` for `_IOR` and `_IOW` encoding. It also assumes compatible definitions of `pid_t` and the networking code paths that implement these requests.

## Integration Points
Referenced by libc, socket utilities, compatibility syscalls, and kernel networking ioctl dispatch. The old timestamp request IDs are also part of the time32 compatibility story.

## Risks
Any renumbering would break userspace binaries immediately. The `_OLD` timestamp ioctl identifiers must remain stable even if newer time64 interfaces exist elsewhere.

## Test/Build Signals
Build signal is inclusion by socket UAPI consumers. Runtime validation comes from `ioctl` tests for socket ownership and timestamp queries rather than from standalone compilation behavior.
