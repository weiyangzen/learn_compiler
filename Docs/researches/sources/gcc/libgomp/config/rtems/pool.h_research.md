# Research: sources/gcc/libgomp/config/rtems/pool.h

## Purpose
Implements RTEMS-specific thread-pool management with optional per-scheduler pool reservoirs and scheduler-priority tuning.

## Important APIs/Data Structures
- `struct gomp_thread_pool_reservoir` holds an availability semaphore, spin lock, stack index, priority, and an array of pool pointers.
- `struct gomp_tls_rtems_data` stores the current thread's reservoir pointer.
- Inline helpers: `gomp_get_thread_pool_reservoir`, `gomp_get_own_thread_pool`, `gomp_get_thread_pool`, `gomp_release_thread_pool`, `gomp_adjust_thread_attr`.

## Control Flow
- `gomp_get_thread_pool_reservoir` lazily binds a thread to the scheduler-specific reservoir and allocates an empty `thread_pool` shell in the thread object.
- `gomp_get_thread_pool` either pops a pool from the reservoir under a spin lock and semaphore or falls back to an owned pool allocation.
- `gomp_release_thread_pool` returns a pool to the reservoir and posts availability.
- `gomp_adjust_thread_attr` upgrades thread attributes to explicit `SCHED_FIFO` with configured priority when the reservoir requests it, calling `gomp_fatal` on pthread attribute failures.

## Dependencies
- Includes `libgomp.h`, `<sys/lock.h>`, and `<string.h>`.
- Uses `gomp_sem_t`, pthread spin locks, scheduler helper APIs, and TLS declared in `proc.c`.

## Integration Points
- Overrides the generic POSIX thread-pool behavior for RTEMS SMP systems where thread creation and scheduler assignment are more tightly controlled.

## Risks
- Reservoir bookkeeping must stay balanced; leaked or double-returned pools corrupt availability counts.
- Scheduler-specific priority assignment can fail at runtime and abort the program.
- The design assumes one reservoir per RTEMS scheduler instance and thread-local binding to that reservoir.

## Test/Build Signals
- Build signal is availability of RTEMS scheduler APIs and pthread spin locks.
- Runtime signal is correct bounded thread-pool reuse under `GOMP_RTEMS_THREAD_POOLS` configurations.
