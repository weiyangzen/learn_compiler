# Research: sources/gcc/libgo/runtime/go-memclr.c

## Purpose
This file implements `runtime.memclrNoHeapPointers` in C with attention to pointer-sized atomicity expectations.

## Important APIs/Data Structures
The main API is `memclrNoHeapPointers(void *p1, uintptr len)`, exported as `runtime.memclrNoHeapPointers`. It operates in pointer-sized chunks using a `volatile uintptr*` when alignment allows.

## Control Flow
The function fast-exits on zero length, falls back to `__builtin_memset` when the region is too small or misaligned to contain pointer-aligned values safely, otherwise clears pointer-sized words in a loop using a volatile store to prevent the compiler from collapsing the loop into a plain memset, and finally clears any trailing bytes with `__builtin_memset`.

## Dependencies
It depends only on runtime type aliases from `runtime.h` and compiler builtins.

## Integration Points
This routine is part of the garbage-collector-sensitive memory-manipulation surface. The name and logic encode the assumption that the cleared region contains no heap pointers requiring write barriers.

## Risks
The correctness requirement is subtle: callers rely on pointer-sized stores not being optimized into a form that violates atomicity expectations. The alignment heuristic also assumes unaligned regions do not contain pointer-aligned pointers worth preserving atomically.

## Test/Build Signals
Validation is mostly indirect: successful libgo/runtime build for supported targets plus runtime tests that exercise the exported symbol or startup path.
