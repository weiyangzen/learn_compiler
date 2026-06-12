# Research: sources/linux/drivers/gpu/drm/drm_exec.c

## Purpose
`drm_exec.c` implements DRM's execution-context helper for locking multiple GEM objects with wound/wait (`ww_mutex`) semantics. It abstracts the retry loop needed by command submission, page-table updates, and other GPU operations that must lock several DMA reservation objects without deadlocking.

## Important APIs/Data Structures
- `struct drm_exec` tracks flags, the dynamic array of locked `struct drm_gem_object *`, the current object count/capacity, a contended object reference, a prelocked object reference, and a `ww_acquire_ctx` ticket.
- `DRM_EXEC_DUMMY` is a sentinel used to force the first pass through `drm_exec_cleanup()` to initialize the wound/wait acquire context.
- `drm_exec_init()` initializes flags, allocates the initial object table, sets the sentinel contention state, and defers allocation failure handling to first use if needed.
- `drm_exec_fini()` unlocks all locked objects, drops references, frees the object table, drops any contended reference, and finalizes the wound/wait context.
- `drm_exec_cleanup()` is the retry-loop gate used by `drm_exec_until_all_locked()`. It reports whether callers should stay in the loop and either completes acquisition, initializes the ticket, or unlocks all objects after contention.
- `drm_exec_lock_obj()`, `drm_exec_unlock_obj()`, `drm_exec_prepare_obj()`, and `drm_exec_prepare_array()` are the main exported operations.

## Control Flow
A caller initializes `struct drm_exec`, enters the macro-managed retry loop, and repeatedly locks or prepares GEM objects. On first cleanup, the dummy contended state is replaced by a real `ww_acquire_ctx`. Each lock attempt first calls `drm_exec_lock_contended()`, which locks a previously contended object in slow-path mode before any other object to break deadlock cycles.

`drm_exec_lock_obj()` then locks the requested object's `dma_resv`. A `-EDEADLK` result stores a referenced contended object and asks the caller to retry. Duplicate locking returns `-EALREADY` unless `DRM_EXEC_IGNORE_DUPLICATES` suppresses it. Successful locks are tracked in the dynamic object array by `drm_exec_obj_locked()`, which grows the table by page-sized chunks and takes a GEM reference for cleanup.

`drm_exec_prepare_obj()` composes locking with `dma_resv_reserve_fences()`. If fence reservation fails, it unlocks that object immediately. `drm_exec_prepare_array()` prepares each object in order and stops on the first error. Finalization reverses the lock order, unlocks every reservation object, and drops all object references.

## Dependencies
The file depends on DRM GEM object reference helpers, `struct drm_exec` declarations/macros from `drm_exec.h`, Linux DMA reservation locking and fence reservation APIs, `reservation_ww_class`, `kvmalloc`/`kvrealloc` allocation behavior, and symbol export/module metadata.

## Integration Points
GPU drivers use this helper around submit and memory-management paths that need multiple GEM reservation locks. After all objects are locked and optional fence slots are reserved, callers can iterate the locked object array with the macros documented in the file and add fences directly to each object's `dma_resv`.

## Risks
Correctness depends on callers honoring the documented retry pattern and checking `-EDEADLK` through the retry macro. Forgetting `drm_exec_fini()` leaks locks and GEM references. Interruptible mode can return lock errors that must propagate cleanly. The object table can fail to grow with `-ENOMEM`. `drm_exec_unlock_obj()` is optimized for recently locked objects and linearly searches backward; using it heavily for old objects is inefficient. Duplicate objects require deliberate flag selection, because default behavior exposes `-EALREADY`.

## Test/Build Signals
Build signals are successful DRM GEM and dma-resv compilation with exported `drm_exec` symbols. Functional tests should cover uncontended multi-object locking, duplicate objects with and without `DRM_EXEC_IGNORE_DUPLICATES`, forced contention and retry behavior, interruptible waits, object-array growth beyond the initial capacity, fence-reservation failure cleanup, explicit unlock of a recent object, and finalization dropping all locks and GEM references.
