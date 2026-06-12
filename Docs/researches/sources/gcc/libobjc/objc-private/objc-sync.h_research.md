# Research: sources/gcc/libobjc/objc-private/objc-sync.h

## Purpose
`objc-private/objc-sync.h` declares the private initializer for the runtime's `@synchronized` subsystem. It keeps startup wiring separate from the public locking API.

## Important APIs/Data Structures
The header declares a single function, `__objc_sync_init(void)`. It defines no structs, constants, or public-facing synchronization results.

## Control Flow
The header itself has no runtime flow. Its sole purpose is to let bootstrap code invoke synchronization setup before any `objc_sync_enter`/`objc_sync_exit` calls occur.

## Dependencies
The header is self-contained except for the include guard and the expectation that `objc-sync.c` provides the implementation. It does not require public Objective-C base types because the initializer takes no arguments.

## Integration Points
`init.c` includes this header and calls `__objc_sync_init()` during first runtime initialization. That call connects bootstrap logic to the striped lock-pool implementation in `objc-sync.c`.

## Risks
If startup sequencing changes and `__objc_sync_init` is skipped, public synchronization APIs may observe uninitialized pool locks and nodes. Because the header is private and minimal, such ordering problems are not visible from the public API surface.

## Test/Build Signals
Build verification is successful linkage between `init.c` and `objc-sync.c`. Runtime verification is that the first `@synchronized` usage can proceed without initialization errors or null lock structures.
