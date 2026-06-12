# Research: sources/llvm-project/compiler-rt/lib/nsan/nsan_thread.cpp

## Purpose
This file implements NSan thread lifecycle management, including stack/TLS discovery, shadow clearing for thread-private memory, allocator cache initialization, fiber stack switching, and thread-specific destructor handling.

## Important APIs/Data Structures
Implemented methods include `NsanThread::Create`, `SetThreadStackAndTls`, `ClearShadowForThreadStackAndTLS`, `Init`, `TSDDtor`, `Destroy`, `ThreadStart`, `GetStackBounds`, stack accessors, `AddrIsInStack`, `StartSwitchFiber`, and `FinishSwitchFiber`. Global state includes `pthread_key_t tsd_key`, `tsd_key_inited`, and thread-local `nsan_current_thread`.

## Control Flow
Thread metadata is mmap-allocated and initialized with callback, argument, and destructor iteration count. `Init` discovers stack/TLS, clears NSan shadow type state for stack, TLS, and dynamic TLS ranges, then initializes the malloc cache. Destruction commits allocator cache state, clears shadow again for later TSD destructors, unmaps metadata, and destroys DTLS state. `NsanTSDDtor` reinserts TSD until destructor iterations are exhausted, then clears the thread-local pointer and destroys the thread object.

## Dependencies
The file depends on pthreads, `nsan.h` shadow helpers, sanitizer TLS discovery, sanitizer POSIX/common memory mapping helpers, and allocator storage.

## Integration Points
`pthread_create` interception creates and starts `NsanThread` objects. `__nsan_init` creates a main-thread object. Allocator and stack unwinding logic query the current thread.

## Risks
Clearing stack/TLS shadow is essential to avoid stale floating-point types in uninstrumented runtime areas. Incorrect TSD destructor iteration handling could leak or prematurely unmap thread metadata. Signal handlers require the atomic fence when clearing current-thread state.

## Test/Build Signals
Runtime validation includes main-thread initialization, pthread-created threads, small/preallocated stack cases, dynamic TLS users, and stack unwinding from diagnostics.
