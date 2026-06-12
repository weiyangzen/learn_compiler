# Research: sources/linux/fs/coda/coda_psdev.h

## Purpose
This header defines the kernel-to-Venus pseudo-device communication structures and declares Venus upcall/downcall APIs used by Coda filesystem operations.

## Important APIs/Data Structures
- `CODA_PSDEV_MAJOR` and `MAX_CODADEVS` describe the Coda pseudo-device major and maximum communication channels.
- `struct upc_req` represents one upcall request, including queue linkage, data buffer, flags, sizes, opcode, unique ID, and wait queue.
- Request flags include async, read, write, and abort markers.
- `struct venus_comm` contains sequence state, pending and processing queues, in-use marker, associated superblock, wait queue, and mutex.
- `coda_vcp()` returns the `venus_comm` from a superblock.
- Declared Venus APIs cover root fid, getattr/setattr, lookup, open/close, create/mkdir/remove/rmdir, readlink, rename, link/symlink, access, pioctl, fsync, statfs, and access intent.

## Control Flow
Filesystem operations call `venus_*` helpers to package requests to the user-space Venus cache manager. Requests move through pending and processing queues in `venus_comm`, with callers sleeping on `upc_req.uc_sleep` until Venus replies or aborts. Downcalls from Venus enter through `coda_downcall()`.

## Dependencies
The header depends on Linux backing-dev, magic, mutex, wait queue, list, and superblock concepts plus Coda protocol types from included Coda headers in users. The actual communication implementation is in Coda psdev/upcall sources outside this subset.

## Integration Points
`dir.c` uses lookup, create, mkdir, link, symlink, remove, rmdir, rename, access, and getattr. `file.c` uses open, close, fsync, and access intent. `cnode.c` uses getattr. Super/statfs and ioctl paths use the other declarations.

## Risks
Size fields are `u_short` and comments note request sizes are limited, so request packing must respect protocol limits. Venus availability and queue state determine filesystem progress. `coda_vcp()` assumes `sb->s_fs_info` is a valid `venus_comm`. Access-intent support can vary and is tracked per open file.

## Test/Build Signals
Build signals include matching prototypes with upcall/psdev definitions. Runtime tests should cover Venus request/reply flow, abort handling, open/close, directory mutations, statfs, access checks, pioctl, and access-intent fallback when unsupported.
