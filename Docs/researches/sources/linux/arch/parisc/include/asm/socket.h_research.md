# Research: sources/linux/arch/parisc/include/asm/socket.h

## Purpose
Adds PARISC socket ABI constants on top of the shared socket uapi, notably the local `SOCK_NONBLOCK` value.

## Important APIs/Data Structures
Important macros/constants: `SOCK_NONBLOCK`.

## Control Flow
Constant definitions only; socket syscalls and libc interfaces consume the values.

## Dependencies
Direct include dependencies: `uapi/asm/socket.h`.

## Integration Points
Used by networking syscall paths and userspace ABI consumers.

## Risks
ABI mismatch would break socket flag handling across kernel/userspace boundaries.

## Test/Build Signals
Signals are successful networking builds and correct `SOCK_NONBLOCK` behavior from userspace.
