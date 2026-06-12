# Research: sources/linux/arch/powerpc/platforms/cell/spufs/syscalls.c

## Purpose
Provides the syscall-side glue that lets userspace create SPU contexts and transfer execution into an SPU. It packages these entry points into the exported `spufs_calls` table used by the broader SPU filesystem layer.

## Important APIs/Data Structures
Defines `do_spu_run()` and `do_spu_create()`, and publishes them through `struct spufs_calls spufs_calls`. It uses `struct file`, `struct path`, `struct dentry`, and `struct spufs_inode_info` to validate context files and route work to `spufs_run_spu()` and `spufs_create()`.

## Control Flow
`do_spu_run()` copies in the next PC, checks that the file uses `spufs_context_fops`, resolves the backing SPU context from the inode, runs the SPU, and copies updated PC/status back to userspace. `do_spu_create()` opens a userspace path with directory lookup semantics, delegates creation to `spufs_create()`, and closes the path transaction.

## Dependencies
Depends on VFS path creation helpers, user copy helpers, and SPUFS-private declarations from `spufs.h`. The actual execution and filesystem object creation are implemented elsewhere, so this file is a narrow adapter rather than a full subsystem.

## Integration Points
Bridges architecture-specific SPU operations into the generic syscall and filesystem layers. The `spufs_calls` vector is the module-facing contract that lets the rest of the kernel call into these operations without duplicating SPU-specific knowledge.

## Risks
The file trusts the surrounding SPUFS implementation for deeper validation; its own checks are intentionally minimal. Misidentifying a file type or mishandling copy-to/from-user errors would surface directly as syscall ABI bugs.

## Test/Build Signals
Build signal is successful linkage of the `spufs_calls` table and syscall helpers into the SPUFS module. Runtime signal is that `spu_run` updates PC/status correctly, rejects non-context files with `-EINVAL`, and that context creation succeeds along normal VFS error paths.
