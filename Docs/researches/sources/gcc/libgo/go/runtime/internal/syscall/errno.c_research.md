# Research: sources/gcc/libgo/go/runtime/internal/syscall/errno.c

## Purpose
This file provides runtime-internal wrappers for reading and writing the C library's thread-local `errno` value. It exists because `errno` is commonly a macro and must be accessed through libc-specific expansion rules rather than as a normal global variable.

## Important APIs/Data Structures
- `getErrno(void)` exported as `runtime/internal/syscall.getErrno`
- `setErrno(uintptr_t)` exported as `runtime/internal/syscall.setErrno`

There are no custom structs; the interface is intentionally minimal.

## Control Flow
Both functions are straight-line:
1. `getErrno` casts the current `errno` to `uintptr_t` and returns it.
2. `setErrno` casts the supplied `uintptr_t` to `int` and assigns it to `errno`.

## Dependencies
- `<errno.h>` for the platform `errno` definition.
- `<stdint.h>` for `uintptr_t`.
- `runtime.h` for `GOSYM_PREFIX` and build integration with libgo symbol naming.

## Integration Points
- The exported names indicate use from Go runtime code that needs libc-compatible error preservation around low-level calls.
- It parallels the public `go/syscall/errno.c` wrapper, but this version is scoped to `runtime/internal/syscall`, keeping runtime dependencies separate from the public syscall package.

## Risks
- Narrowing from `uintptr_t` to `int` assumes callers only pass valid errno-domain values.
- Behavior depends on libc’s `errno` model being accessible via the macro in the current compilation unit.
- Because `errno` is thread-local on most systems, misuse across thread transitions would produce misleading errors, though the wrapper itself is correct.

## Test/Build Signals
- The file is tiny and infrastructure-oriented, which suggests validation happens indirectly through runtime/syscall behavior rather than dedicated standalone tests.
- The 2022 copyright date compared with the older public syscall wrapper suggests this internal copy supports newer package factoring rather than new functionality.
