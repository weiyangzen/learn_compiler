# Research: sources/gcc/libgo/go/syscall/errno.c

## Purpose
This file provides public syscall-package wrappers for reading and writing libc `errno`. It exists because `errno` is typically a macro and must be accessed through the C compilation environment rather than as a stable symbol from Go.

## Important APIs/Data Structures
- `GetErrno(void)` exported as `syscall.GetErrno`
- `SetErrno(uintptr_t)` exported as `syscall.SetErrno`

No custom data structures are involved.

## Control Flow
Both functions are straight-line wrappers:
1. `GetErrno` returns the current `errno` cast to `uintptr_t`.
2. `SetErrno` stores the provided value into `errno` after casting to `int`.

## Dependencies
- `<errno.h>`
- `<stdint.h>`
- `runtime.h`

## Integration Points
- Used by generated or handwritten syscall wrappers that need to capture `errno` after a failing C or libc call.
- Closely related to the internal runtime variant, but this copy exports symbols in the public `syscall` namespace.

## Risks
- The cast from `uintptr_t` to `int` assumes callers supply sensible errno values.
- Correctness depends on libc exposing thread-local `errno` properly through the macro expansion in this translation unit.

## Test/Build Signals
- Its tiny size and utility role imply testing is indirect through syscall wrapper behavior.
- The older copyright date compared with the runtime-internal copy suggests it is long-standing compatibility infrastructure.
