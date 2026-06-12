# Research: sources/gcc/libgomp/critical.c

## Purpose
`critical.c` implements the runtime entry points behind OpenMP `critical` regions, including unnamed critical sections and named critical sections that need per-name locks.

## Important APIs/Data Structures
- Exported ABI entry points: `GOMP_critical_start`, `GOMP_critical_end`, `GOMP_critical_name_start`, `GOMP_critical_name_end`.
- Internal lock state: `default_lock` for unnamed critical regions and `create_lock_lock` as a fallback allocator guard when lock creation cannot use atomic CAS.
- Uses `gomp_mutex_t` plus `gomp_mutex_init`, `gomp_mutex_lock`, `gomp_mutex_unlock`, and `gomp_mutex_destroy`.

## Control Flow
- `GOMP_critical_start` issues a release fence for the implicit OpenMP flush, then locks the process-wide `default_lock`.
- `GOMP_critical_end` simply unlocks the default mutex.
- `GOMP_critical_name_start` resolves a lock for a particular named critical region:
  - It first tries the zero-initialized-in-pointer-space optimization when `gomp_mutex_t` fits inside `void *`.
  - Otherwise it lazily allocates a heap mutex and publishes it either through `__sync_val_compare_and_swap` or, without sync builtins, under `create_lock_lock`.
- `GOMP_critical_name_end` reconstructs the same lock location and unlocks it.
- If zero-initialized mutexes are not supported, a constructor initializes the static locks at load time.

## Dependencies
- Depends on `libgomp.h` for mutex primitives and memory-allocation helpers.
- Uses `stdlib.h` and `free` only for losing a CAS race on lock allocation.
- Build behavior changes with `GOMP_MUTEX_INIT_0` and `HAVE_SYNC_BUILTINS`.

## Integration Points
- Called by compiler-generated OpenMP code through the `GOMP_*` ABI.
- Shares mutex semantics with the generic locking layer and whatever platform-specific `gomp_mutex_t` implementation was configured.

## Risks
- Named critical lock publication is concurrency-sensitive; any mismatch between lock creation and unlock path would deadlock or corrupt memory.
- Heap-backed named locks are intentionally never reclaimed, which avoids races but makes lifetime effectively process-wide.
- The implicit flush relies on the explicit fence before locking the default region.

## Test/Build Signals
- Clear build-time split between CAS-based initialization and `create_lock_lock` fallback.
- Constructor presence depends on whether zero-initialized mutexes are valid on the target.
- This file exports stable `GOMP_*` symbols and is part of the external runtime ABI.
