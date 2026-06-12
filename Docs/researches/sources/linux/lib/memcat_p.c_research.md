# Research: sources/linux/lib/memcat_p.c

## Purpose
This file merges two NULL-terminated pointer arrays into a newly allocated NULL-terminated pointer array. It is a pointer-array analogue to simple memory concatenation helpers.

## Important APIs/Data Structures
The exported API is `__memcat_p(void **a, void **b)`. Inputs and output are arrays of `void *` terminated by a NULL pointer. Allocation uses `kmalloc_array`.

## Control Flow
The function counts elements in both arrays, adds one slot for the terminator, allocates the destination array, and then copies pointers backward from the end of the second array into the new buffer, switching to the first array when it reaches the beginning of `b`.

## Dependencies
It depends on `linux/slab.h` for allocation and export support. It uses `GFP_KERNEL`, so callers must be in a sleepable allocation context.

## Integration Points
The symbol is exported GPL-only for kernel users needing to combine pointer lists. Callers own the returned allocation and must free it appropriately.

## Risks
Both input arrays must be valid and NULL-terminated; otherwise counting can walk out of bounds. Allocation failure returns NULL. The function copies pointers only, not pointed-to objects.

## Test/Build Signals
There is no listed direct test. Build success confirms the helper compiles; runtime validation should include empty arrays, allocation failure handling, and ordering checks.
