# Research: sources/gcc/libgo/go/runtime/testdata/testprogcgo/lockosthread.c

## Purpose
This file is a tiny support helper for a runtime cgo test related to thread lifecycle and `LockOSThread` behavior. It gives C code a way to record that a thread-exit path ran.

## Important APIs/Data Structures
- Global `uint32_t threadExited`
- `setExited(void *x)` increments `threadExited` using `__sync_fetch_and_add`

No custom structs are present.

## Control Flow
`setExited` ignores its argument and performs one atomic increment on the global counter. The helper is designed for registration as a callback or destructor-style hook where only the side effect matters.

## Dependencies
- `<stdint.h>`
- GCC legacy atomic builtin `__sync_fetch_and_add`
- Build tags exclude Plan 9 and Windows, which implies Unix-style threading assumptions in the surrounding test

## Integration Points
- The exported global and function can be observed from Go test code to confirm that a C-side thread-exit callback fired.
- The opaque argument signature makes it suitable for pthread-related hooks even though this file does not register them itself.

## Risks
- The global counter is process-wide, so repeated tests in the same process must manage/reset expectations externally.
- It uses older `__sync` builtins instead of `__atomic`, which is fine for a test helper but means memory-order semantics are less explicit.

## Test/Build Signals
- Path and build tags mark it as test-only cgo glue.
- The entire file exists to expose a single atomic signal, which is typical of synchronization probes used in runtime regression tests.
