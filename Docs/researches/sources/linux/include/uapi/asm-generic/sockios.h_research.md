# Research: sources/linux/include/uapi/asm-generic/sockios.h

## Purpose
This header defines generic socket-level ioctl command numbers. It is the small ABI layer used by socket file descriptors for ownership, process group, out-of-band mark, and timestamp ioctls.

## Important APIs and Data Structures
The exported constants are `FIOSETOWN`, `SIOCSPGRP`, `FIOGETOWN`, `SIOCGPGRP`, `SIOCATMARK`, `SIOCGSTAMP_OLD`, and `SIOCGSTAMPNS_OLD`. There are no structs in this file; the ioctl number and the command-specific pointer type are interpreted by the socket ioctl implementation.

## Control Flow
There is no runtime flow or conditional compilation beyond the include guard. The header is a flat list of numeric command definitions in the `0x8901` through `0x8907` range.

## Dependencies
The file has no includes. It is included by generic or architecture socket headers, notably `asm-generic/socket.h` through `asm/sockios.h`.

## Integration Points
These constants integrate with `ioctl(fd, ...)` on sockets, network stack ownership handling for `SIGIO`, process group management, `SIOCATMARK` out-of-band TCP handling, and legacy socket timestamp retrieval.

## Risks
The values are ABI-stable. Timestamp commands with `_OLD` suffix are sensitive to timeval/timespec layout and should be considered part of time32 compatibility. Misusing these command numbers on non-socket file descriptors depends on each file type's ioctl dispatch.

## Test and Build Signals
Useful signals include UAPI compilation, socket ioctl selftests, async I/O ownership tests, TCP out-of-band data tests for `SIOCATMARK`, and compat tests around old timestamp ioctls.
