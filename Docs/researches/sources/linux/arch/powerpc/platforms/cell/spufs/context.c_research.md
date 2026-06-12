# Research: sources/linux/arch/powerpc/platforms/cell/spufs/context.c

## Purpose
- Owns `struct spu_context` allocation, refcounting, teardown, and saved-state acquisition helpers.
- Establishes the baseline execution model for every `spufs` context before the scheduler or file interfaces touch it.

## Important APIs/Data Structures
- `atomic_t nr_spu_contexts`: global count used by `sched.c` load reporting.
- Lifecycle APIs: `alloc_spu_context()`, `destroy_spu_context()`, `get_spu_context()`, and `put_spu_context()`.
- State helpers: `spu_forget()`, `spu_unmap_mappings()`, `spu_acquire_saved()`, `spu_release_saved()`.

## Control Flow
- `alloc_spu_context()` allocates zeroed state, initializes the CSA with `spu_init_csa()`, initializes all mutexes/waitqueues/lists, attaches to a gang if provided, seeds scheduling/accounting fields, and starts in `SPU_STATE_SAVED` with `ctx->ops = &spu_backing_ops`.
- `destroy_spu_context()` deactivates the context under `state_mutex`, finalizes the CSA, removes gang/profiler references, frees the switch log, and decrements the global count.
- `spu_forget()` is the teardown path used when a directory is removed; it forces the context saved if necessary, drops the owner `mm`, and releases the state lock.
- `spu_acquire_saved()` and `spu_release_saved()` bracket callers that require a stable saved image and optionally requeue contexts that had been active.

## Dependencies
- Depends on `spufs.h` for the context definition and scheduler entry points.
- Depends on external CSA helpers `spu_init_csa()` and `spu_fini_csa()`.
- Uses `sputrace.h` trace helpers for lifecycle instrumentation.

## Integration Points
- `inode.c` allocates contexts during directory creation and eventually calls `spu_forget()` during removal.
- `file.c`, `coredump.c`, and many attribute operations rely on `spu_acquire_saved()` to get a quiescent CSA image.
- `sched.c` uses the initialized waitqueues, runqueue links, and scheduling metadata seeded here.

## Risks
- The distinction between `spu_acquire()` and `spu_acquire_saved()` is important; using the lighter lock in saved-only paths can expose partially live hardware state.
- `spu_forget()` open-codes part of the acquire/deactivate sequence and assumes the context will not be rescheduled afterward.
- Mapping invalidation must stay aligned with every mmap-capable file type or userspace could retain stale PFN mappings across save/restore.

## Test/Build Signals
- Built into `spufs.o`.
- `nr_spu_contexts` feeds `/proc/spu_loadavg` from `sched.c`, giving a runtime signal that allocation and teardown accounting are consistent.
