# Research: sources/linux/tools/perf/util/pstack.c

## Purpose
`pstack.c` implements a small fixed-capacity stack of pointers. It provides allocation, deletion, push, peek, empty-check, and removal by pointer value.

## Important APIs/data structures
The private `struct pstack` stores `top`, `max_nr_entries`, and a flexible array of `void *entries`. Public functions are `pstack__new`, `pstack__delete`, `pstack__empty`, `pstack__remove`, `pstack__push`, and `pstack__peek`.

## Control flow
Creation allocates one object large enough for the header plus `max_nr_entries` pointers and records the capacity. Push appends at `top` unless the stack is full, logging an error on overflow. Peek returns the last pushed pointer or `NULL` for an empty stack. Remove scans from the top down for a matching pointer, shifts later entries left with `memmove` when removing from the middle, decrements `top`, and logs an error if the pointer is absent.

## Dependencies
The implementation uses `zalloc`, `free`, `memmove`, `debug.h` logging, and Linux kernel helper headers. The API is declared in `pstack.h`.

## Integration points
This is a general utility for perf code that needs LIFO pointer tracking with occasional removal of arbitrary entries. It does not own the pointed-to objects; it only tracks pointer values.

## Risks
There is no synchronization. `top` and capacity are `unsigned short`, so it is not suitable for large stacks. Removing from an empty stack would underflow `last_index` if called while empty, though the loop exits before using entries; callers should avoid meaningless removals. Overflow and missing-entry cases log errors but do not return status.

## Test/build signals
Unit-style checks should cover allocation failure, empty peek, push to capacity, overflow logging, removing top/middle/bottom entries, removing absent entries, and deletion without freeing pointed-to objects.
