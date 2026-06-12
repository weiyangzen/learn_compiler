# Research: sources/gcc/libgfortran/caf/shmem/thread_support.c

## Purpose
`thread_support.c` provides the cross-platform synchronization substrate for the SHMEM backend. On POSIX it initializes process-shared pthread primitives; on Windows/Cygwin it emulates shared mutexes and condition variables with named kernel objects and shared bookkeeping.

## Important APIs/data structures
- POSIX initializers:
  - `initialize_shared_mutex`
  - `initialize_shared_errorcheck_mutex`
  - `initialize_shared_condition`
- Windows implementations of:
  - `thread_support_init_supervisor`
  - `caf_shmem_mutex_lock/trylock/unlock`
  - `caf_shmem_cond_wait/broadcast/signal/update_count`
  - `thread_support_cleanup`
- Windows handle cache helpers `get_handle`, `get_mutex`, `get_condvar`
- Bitmap helpers for per-image condition signaling

## Control flow
The file is split by platform. POSIX logic is straightforward: create process-shared pthread mutex/condition attributes and initialize the objects in shared memory. Windows logic is more involved: synchronization objects are named from the shared-memory parent pid, lazily created/opened, cached in a handle table, and used with semaphores plus a shared bitmap to emulate condition-variable wakeups targeted at specific images or all images.

## Dependencies
- `thread_support.h`
- On Windows: `caf_error.h`, `supervisor.h`, `teams_mgmt.h`
- OS threading APIs (`pthread` or Win32 synchronization functions)

## Integration points
Every SHMEM synchronization primitive depends on this layer: allocator locks, team barriers, collective mutexes, event signaling, sync tables, and supervisor tracking.

## Risks
- Windows emulation is significantly more complex than the POSIX path and therefore higher risk.
- Named-handle lifecycle and `global_used_handles` accounting must stay consistent across processes.
- Robust mutex behavior differs by platform; POSIX may get `PTHREAD_MUTEX_ROBUST`, while Windows semantics are custom.

## Test/build signals
- Platform-specific coarray tests matter here.
- Deadlocks, missed wakeups, or handle leaks are the main failure signatures.
