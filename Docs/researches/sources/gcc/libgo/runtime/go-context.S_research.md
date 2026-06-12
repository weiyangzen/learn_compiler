# Research: sources/gcc/libgo/runtime/go-context.S

## Purpose
This runtime assembly file provides a minimal context-save/restore mechanism for libgo on x86_64 Linux without CET. It is a lightweight substitute for full libc `getcontext`/`setcontext`, saving only callee-save registers plus `SP` and `PC`.

## Important APIs/Data Structures
The exported entry points are `__go_getcontext`, `__go_setcontext`, and `__go_makecontext`. The implicit data structure is a caller-provided context record with slots defined by offsets like `RBP_OFF`, `RBX_OFF`, `SP_OFF`, and `PC_OFF`.

## Control Flow
`__go_getcontext` copies callee-save registers, captures the return PC from the current stack, computes the caller-visible stack pointer, and returns normally. `__go_setcontext` restores registers and stack pointer and jumps to the saved PC. `__go_makecontext` prepares a fresh stack by aligning it, pushing a dummy return address, and recording the target function entry point.

## Dependencies
It depends on x86_64 SysV register conventions, GNU assembler syntax, and the surrounding runtime code using a context object laid out exactly as these offsets expect. The top-level preprocessor guard intentionally disables this file on unsupported targets or CET builds.

## Integration Points
This file supports runtime mechanisms that need cooperative context switching without preserving full signal masks or FP state. It is part of the low-level runtime substrate rather than public API surface.

## Risks
Any drift in context-structure layout or calling convention will cause catastrophic corruption. The deliberate omission of signal-mask and floating-point state also means callers must use it only in scenarios where that reduced context is sufficient.

## Test/Build Signals
Validation is mostly indirect: successful libgo/runtime build for supported targets plus runtime tests that exercise the exported symbol or startup path.
