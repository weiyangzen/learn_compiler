# Research: sources/linux/include/uapi/linux/coda.h

## Purpose
This header defines the userspace/kernel protocol for the Coda distributed filesystem, including Venus RPC opcodes, file identifiers, vnode attributes, directory entries, upcall/downcall payloads, pioctl data, and mount data.

## Important APIs/Data Structures
Core types include `struct CodaFid`, `struct venus_dirent`, `struct coda_vattr`, `struct coda_statfs`, `struct coda_in_hdr`, `struct coda_out_hdr`, `union inputArgs`, `union outputArgs`, and `union coda_downcalls`. Opcode constants cover root, open, close, lookup, create, remove, link, rename, mkdir, rmdir, symlink, readlink, fsync, statfs, store/release, access intent, and Venus-to-kernel invalidation downcalls. `struct ViceIoctl`, `struct PioctlData`, and `struct coda_mount_data` support control and mount paths.

## Control Flow
The kernel sends upcalls with `coda_in_hdr`; Venus replies with matching `coda_out_hdr` records using the `unique` field. Downcalls such as purge, zap, flush, and replace invalidate or update kernel cache state. Mount passes an opened device FD through `coda_mount_data`.

## Dependencies
The header depends on Linux time/types, ioctl encoding, `__user` annotations, and compatibility typedefs for older Coda platforms.

## Integration Points
It integrates the Coda kernel filesystem, the Venus userspace cache manager, pioctl control operations, and mount helpers.

## Risks
This is a legacy binary protocol with pointer placeholders, variable data areas, and versioned semantics. Header fields must remain at fixed positions, especially opcode/unique. Cache invalidation downcalls and `CODA_NOCACHE` handling are correctness-sensitive.

## Test/Build Signals
Build signals are successful inclusion by Coda kernel and Venus userspace code. Runtime signals include mount negotiation with `CODA_KERNEL_VERSION`, successful lookup/open/readlink/statfs exchanges, and cache purges or replaces affecting kernel-visible state.
