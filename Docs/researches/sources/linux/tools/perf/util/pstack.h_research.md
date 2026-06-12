# Research: sources/linux/tools/perf/util/pstack.h

## Purpose
`pstack.h` declares the opaque pointer-stack utility implemented in `pstack.c`. It gives callers a small LIFO container without exposing its internal storage.

## Important APIs/data structures
The header forward-declares `struct pstack` and exports `pstack__new`, `pstack__delete`, `pstack__empty`, `pstack__remove`, `pstack__push`, and `pstack__peek`. The values stored are raw `void *` pointers.

## Control flow
Callers allocate a stack with a fixed maximum entry count, push pointers, inspect the top with `peek`, optionally remove a known pointer from anywhere in the stack, and release the container with `delete`.

## Dependencies
The only direct dependency is `stdbool.h`. Implementation details are intentionally hidden from users of the header.

## Integration points
This header is included by perf utility code that needs pointer stack behavior while keeping allocation and bounds handling centralized.

## Risks
The API has no return status for push or remove, so callers cannot programmatically detect overflow or absent entries. The stack does not manage pointed-to object lifetimes and is not thread-safe.

## Test/build signals
Compile-time signal is successful inclusion without requiring implementation internals. Runtime checks belong with `pstack.c` tests for capacity, ordering, and removal behavior.
