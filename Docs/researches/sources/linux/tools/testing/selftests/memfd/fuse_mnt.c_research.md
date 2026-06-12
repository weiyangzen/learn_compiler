# Research: sources/linux/tools/testing/selftests/memfd/fuse_mnt.c

## Purpose
This program implements a tiny read-only FUSE filesystem exposing one file, `/memfd`, with delayed direct-IO reads. It is used to pin user pages long enough for memfd sealing race tests.

## Important APIs/Data Structures
It uses FUSE version 26 and defines `memfd_ops` with `.getattr`, `.readdir`, `.open`, and `.read`. The only file path is `/memfd`, with content `memfd-example-content`; `memfd_open()` sets `fi->direct_io = 1`.

## Control Flow
FUSE dispatch calls return directory metadata, list `.`/`..`/`memfd`, enforce read-only opens, and sleep for one second before copying requested content during reads. `main()` passes the operations table to `fuse_main()`.

## Dependencies
It depends on libfuse headers/libraries, a FUSE-capable system, and permissions to mount via the wrapper script.

## Integration Points
`run_fuse_test.sh` mounts this filesystem at `./mnt`, then runs `fuse_test` against `./mnt/memfd`. The delayed direct-IO read creates the GUP pin window used by the race test.

## Risks
FUSE API version 26 and direct-IO behavior must match expectations. The one-second delay makes tests slower but deterministic; if reads are not direct-IO, the pinning race may not be exercised.

## Test/Build Signals
Build requires FUSE development support. Runtime success is indirect: `fuse_test` should complete with `fuse: DONE`, and the wrapper should unmount and remove `mnt`.
