# Research: sources/gcc/libobjc/objc/objc-sync.h

## Purpose
`objc/objc-sync.h` declares the public API used to implement Objective-C `@synchronized` blocks in the GNU runtime. It defines the lock/unlock entry points and the small error-code surface callers can observe.

## Important APIs/Data Structures
The exported functions are `objc_sync_enter(id object)` and `objc_sync_exit(id object)`. The file also defines the result-code enum values `OBJC_SYNC_SUCCESS`, `OBJC_SYNC_NOT_OWNING_THREAD_ERROR`, `OBJC_SYNC_TIMED_OUT`, and `OBJC_SYNC_NOT_INITIALIZED`.

## Control Flow
The documented control flow is compiler-driven: entering a `@synchronized(object)` block calls `objc_sync_enter(object)`, and block exit calls `objc_sync_exit(object)`. The comments note that `nil` currently behaves as a no-op, though callers are warned not to depend on that behavior as a formal contract.

## Dependencies
The header depends on `objc.h` for `id` and on `objc-decls.h` for export markup. Its runtime behavior is implemented in `objc-sync.c`, with private startup wiring declared in `objc-private/objc-sync.h`.

## Integration Points
`init.c` must initialize the synchronization subsystem before these public APIs are used, and `objc-sync.c` supplies the actual striped lock-pool behavior. The enum values here are the public reflection of success and error states produced by that implementation.

## Risks
The public API is intentionally narrow, so subtle behavior like recursive locking and TLS cache use is invisible to callers. The presence of error codes such as `OBJC_SYNC_NOT_INITIALIZED` implies initialization ordering matters, even though the current implementation is designed to be prepared during runtime bootstrap.

## Test/Build Signals
A correct build exports both functions and the enum definitions compile for consumers. Runtime success means generated `@synchronized` code can enter and exit without deadlocks, returns `OBJC_SYNC_SUCCESS` on the normal path, and reports ownership mistakes via `OBJC_SYNC_NOT_OWNING_THREAD_ERROR`.
