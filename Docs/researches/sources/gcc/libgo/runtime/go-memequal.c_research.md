# Research: sources/gcc/libgo/runtime/go-memequal.c

## Purpose
This file implements the runtime memory-equality helper `runtime.memequal`.

## Important APIs/Data Structures
The only exported API is `_Bool memequal(void *p1, void *p2, uintptr len)`, aliased to `runtime.memequal` and marked `no_split_stack`.

## Control Flow
The implementation is a single call to `__builtin_memcmp` and returns whether the comparison result is zero.

## Dependencies
It depends only on runtime type aliases and compiler builtins.

## Integration Points
This helper backs equality checks for runtime or compiler-generated code that wants a stable low-level byte-comparison entry point.

## Risks
The implementation is simple, but it inherits the usual caveats of bytewise equality: callers must ensure the compared memory has deterministic padding and representation semantics.

## Test/Build Signals
Validation is mostly indirect: successful libgo/runtime build for supported targets plus runtime tests that exercise the exported symbol or startup path.
