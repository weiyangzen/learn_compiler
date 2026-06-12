# Research: sources/linux/arch/powerpc/platforms/cell/spufs/inode.c

## Purpose
- Implements the `spufs` filesystem type, inode allocation, mount parsing, and creation/removal of context and gang directories.
- Connects the syscall-facing `spufs_create()` entry point to actual VFS objects and context allocation.

## Important APIs/Data Structures
- `struct spufs_sb_info`: mount-level debug flag.
- `struct spufs_inode_info`: inode wrapper declared in `spufs.h`, allocated from `spufs_inode_cache`.
- Context creation helpers: `spufs_mkdir()`, `spufs_create_context()`, `spufs_create_gang()`, `spufs_create()`.
- Mount plumbing: `spufs_fs_context`, `spufs_fs_parameters[]`, `spufs_init_fs_context()`, `spufs_fill_super()`, and module init/exit.
- Global `isolated_loader` and `isolated_loader_size` used for isolated execution mode.

## Control Flow
- Module init creates the inode slab cache, initializes the scheduler, registers syscall callbacks, registers the filesystem, and optionally loads the SPU isolation loader from device tree.
- `spufs_create()` validates flags and directory placement, then creates either a gang directory or a context directory.
- `spufs_create_context()` handles privilege checks, isolate-mode availability, gang liveness, optional affinity validation, context directory creation, affinity wiring, and opening the new directory FD returned to userspace.
- `spufs_fill_dir()` populates new context directories from the descriptor arrays exported by `file.c`.
- Directory close/removal paths call `spu_forget()` and decrement gang liveness, potentially recursively removing dead gang directories.

## Dependencies
- Depends on `file.c` descriptor arrays and `spufs_context_fops`.
- Uses `alloc_spu_context()` from `context.c` and `alloc_spu_gang()` from `gang.c`.
- Depends on `spu_management_ops` and `cbe_spu_info` defined in platform code.
- Uses OF/device-tree APIs for optional isolated-loader extraction.

## Integration Points
- `spu_syscalls.c` invokes `spufs_create()` through the registered `spufs_calls` table.
- `sched.c` must be initialized before contexts can run, so module init orders `spu_sched_init()` before filesystem registration.
- Affinity setup cooperates with `sched.c` by populating gang fields such as `aff_ref_ctx`, `aff_list_head`, and per-context offsets/head markers.

## Risks
- Directory lifecycle is coupled to open file descriptors; `alive` tracking in gangs must match VFS open/close behavior exactly.
- Affinity validation assumes at least one SPU exists in `cbe_spu_info[0].spus` and checks list topology carefully; bugs here are difficult to diagnose.
- Isolated mode depends on device-tree-provided loader bytes and manual page allocation/copying.

## Test/Build Signals
- Built into `spufs.o` and registered under filesystem name `spufs`.
- Mount options `uid=`, `gid=`, `mode=`, and `debug` are parsed here.
- A successful mount plus `spu_create` syscall should yield context or gang directories populated from `file.c`.
