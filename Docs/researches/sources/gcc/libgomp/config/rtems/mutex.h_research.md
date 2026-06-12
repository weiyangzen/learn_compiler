# Research: sources/gcc/libgomp/config/rtems/mutex.h

## Purpose
Defines the RTEMS private mutex abstraction for libgomp using RTEMS kernel lock primitives.

## Important APIs/Data Structures
- `typedef struct _Mutex_Control gomp_mutex_t;`
- `GOMP_MUTEX_INIT_0` is `1`.
- Inline APIs: `gomp_mutex_init`, `gomp_mutex_lock`, `gomp_mutex_unlock`, `gomp_mutex_destroy`.

## Control Flow
- Each helper forwards directly to `_Mutex_Initialize`, `_Mutex_Acquire`, `_Mutex_Release`, and `_Mutex_Destroy`.

## Dependencies
- Includes `<sys/lock.h>`.

## Integration Points
- Used by RTEMS barrier and generic runtime code that needs internal mutual exclusion.

## Risks
- Like other inline wrappers, no error handling is surfaced to callers.
- `GOMP_MUTEX_INIT_0 == 1` means explicit initialization is required despite zero-filled storage.

## Test/Build Signals
- Build signal is RTEMS lock API availability.
- Runtime signal is correct synchronization in RTEMS barrier and pool code.
