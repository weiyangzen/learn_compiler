# Research: sources/gcc/libgomp/config/rtems/sem.h

## Purpose
Defines the RTEMS private semaphore abstraction used by libgomp.

## Important APIs/Data Structures
- `typedef struct _Semaphore_Control gomp_sem_t;`
- Inline APIs: `gomp_sem_init`, `gomp_sem_wait`, `gomp_sem_post`, `gomp_sem_getcount`, `gomp_sem_destroy`.

## Control Flow
- Initialization, wait, post, and destroy forward directly to RTEMS `_Semaphore_*` kernel helpers.
- `gomp_sem_getcount` performs a relaxed atomic load of the internal `_count` field.

## Dependencies
- Includes `<sys/lock.h>`.

## Integration Points
- Provides the semaphore primitive used by RTEMS barrier code and thread-pool reservoirs.

## Risks
- Reading `sem->_count` reaches into RTEMS internal representation, so this code is tightly coupled to RTEMS semaphore internals.
- As with the mutex wrapper, errors are not surfaced through the libgomp API.

## Test/Build Signals
- Build signal is availability of RTEMS semaphore definitions.
- Runtime signal is correct blocking/unblocking behavior in barriers and pool reservoirs.
