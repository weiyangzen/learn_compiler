# Research: sources/gcc/libgm2/libm2min/libc.c

## Purpose
This file supplies minimal libc symbol stubs expected by the stripped-down runtime. It defines `abort` and `exit` in environments where the minimal Modula-2 runtime does not want to depend on a full system implementation.

## Important APIs/data structures
- Exported symbols: `abort(void)` and `exit(int)`.
- Compiler intrinsic: `__builtin_unreachable()`.

## Control flow
Both functions ignore normal libc semantics. They contain only comments indicating that system-dependent code should be added and then invoke `__builtin_unreachable()`. The practical effect is that any actual call into these stubs is undefined from the program's perspective and treated by the compiler as impossible control flow.

## Dependencies
- `config.h`.
- Optional `stdlib.h` inclusion, though the file provides its own definitions.

## Integration points
- Built into `libm2min` as part of the minimal runtime.
- Exists to satisfy expected runtime symbols without linking the normal libc implementation in the same way as the full runtime.

## Risks
- These are not functional implementations. If `abort` or `exit` is ever reached at runtime, behavior is effectively undefined and likely catastrophic.
- Defining standard libc symbols in a library can create subtle link-order or symbol interposition issues.
- The comments show this file is a placeholder, not a completed portability layer.

## Test/build signals
- Build success only proves the symbols are defined, not that they are safe to execute.
- Any runtime path that reaches these functions should be treated as a failure scenario during testing.
