# Research: sources/llvm-project/compiler-rt/lib/memprof/memprof_posix.cpp

## Purpose
Implements POSIX thread-specific data wrappers for MemProf. It supplies the TSD operations declared in `memprof_internal.h`.

## Important APIs/Data Structures
Important APIs and data include static `pthread_key_t tsd_key`, `tsd_key_inited`, `TSDInit`, `TSDGet`, `TSDSet`, and `PlatformTSDDtor`.

## Control Flow
The flow initializes a pthread key with a destructor, reads and writes the current thread's MemProf TSD value through pthread-specific storage, and calls the platform destructor path when pthread invokes it.

## Dependencies
Depends on pthreads, MemProf internal declarations, and sanitizer platform guards for POSIX builds.

## Integration Points
Integrates with `memprof_rtl.cpp` initialization via `TSDInit(PlatformTSDDtor)` and with MemProf thread lifecycle by storing current thread state in TSD.

## Risks
Risks include key initialization ordering, destructor iteration semantics, and missing TSD cleanup for unusual thread exits. Callers assume TSD is initialized before use.

## Test/Build Signals
Build signals are POSIX platform compilation. Tests should create and destroy threads, verify current-thread lookup through TSD, and exercise destructor behavior.

## Additional Notes
Additional notes: `PlatformTSDDtor` currently delegates by setting the TSD slot to null after receiving a destructor callback, matching the runtime's expectation that thread teardown is handled elsewhere. The `CHECK(tsd_key_inited)` guards make misuse visible during development rather than silently losing current-thread state.
