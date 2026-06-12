# Research: sources/linux/arch/powerpc/platforms/cell/spufs/spufs.h

## Purpose
- Central shared header for the `spufs` subsystem.
- Defines core context/gang/inode structures, backend vtables, helper macros, exported interfaces, and filesystem layout descriptors.

## Important APIs/Data Structures
- Core structs: `spu_context`, `spu_gang`, `spu_context_ops`, `spufs_inode_info`, `spufs_tree_descr`, `spufs_coredump_reader`, and `mfc_dma_command`.
- Constants for filesystem magic and mmap region sizes.
- Scheduling flags such as `SPU_SCHED_NOTIFY_ACTIVE`, `SPU_SCHED_WAS_ACTIVE`, and `SPU_SCHED_SPU_RUN`.
- Inline lock helpers `spu_acquire()` and `spu_release()`.
- `spufs_wait()` macro that sleeps while temporarily dropping `ctx->state_mutex`.

## Control Flow
- This header does not implement control flow directly, but it standardizes the locking model and backend dispatch contract that nearly every C file in the subset follows.
- `spufs_wait()` is especially important: it codifies the pattern of preparing a wait, dropping `state_mutex`, sleeping, then reacquiring the mutex before reevaluating a condition.

## Dependencies
- Pulls in generic kernel refcounting, locking, filesystem, CPU-mask, and signal headers.
- Depends on architecture SPU/CSA/info headers for hardware-facing fields embedded in `spu_context`.

## Integration Points
- Included by all `spufs` C files in this subset and referenced by external SPU support code through exported declarations.
- Declares save/restore primitives implemented indirectly via generated `switch.o`.
- Declares exported arrays from `file.c` that `inode.c` and `coredump.c` consume.

## Risks
- Because this header embeds large cross-file contracts, stale declarations or field layout mismatches would have wide-ranging effects.
- The `spufs_wait()` macro assumes a local variable named `ctx`; misuse outside that pattern would silently compile incorrectly.
- `spu_context` combines scheduling, VFS mapping, hardware, and statistics concerns, making structural changes high-risk.

## Test/Build Signals
- Any compile across the `spufs` subsystem exercises this header.
- Presence of declarations for `spu_save`, `spu_restore`, and directory descriptors makes it the clearest map of the subsystem’s public internal API surface.
