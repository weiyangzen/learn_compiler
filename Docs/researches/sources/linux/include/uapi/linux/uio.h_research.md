# Research: sources/linux/include/uapi/linux/uio.h

## Purpose
This header exports scatter/gather I/O vector structures and related DMA-BUF control-message helpers for userspace-visible Linux APIs.

## Important APIs/Data Structures
`struct iovec` contains a user pointer and `__kernel_size_t` length. `struct dmabuf_cmsg` describes a fragment offset, size, token, DMA-BUF ID, and reserved flags. `struct dmabuf_token` describes token ranges. `UIO_FASTIOV` and `UIO_MAXIOV` define small-stack and maximum vector counts.

## Control Flow
System calls and socket APIs consume arrays of `iovec` entries to gather input or scatter output. DMA-BUF control-message structures accompany device-memory networking flows that need fragment metadata and return tokens.

## Dependencies
It includes `linux/compiler.h` for `__user` and `linux/types.h` for kernel-sized integer aliases.

## Integration Points
It is shared by readv/writev-style system calls, message send/receive APIs, and device-memory networking paths.

## Risks
Pointer and length layout must match userspace ABI on each architecture. Vector count limits protect kernel allocation and iteration paths.

## Test/Build Signals
Build checks include userspace inclusion and structure layout. Runtime signals include correct vectored I/O behavior and proper rejection of too many vectors or invalid user pointers.
