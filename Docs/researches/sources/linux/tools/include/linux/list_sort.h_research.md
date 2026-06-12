# Research: sources/linux/tools/include/linux/list_sort.h

## Purpose
Declares the kernel-style linked-list sorting API for tools.

## Important APIs/data structures
`list_cmp_func_t` comparator typedef and `list_sort(void *priv, struct list_head *head, list_cmp_func_t cmp)` declaration.

## Control flow
No implementation is present in the header; callers provide a comparator and link against the list sort implementation.

## Dependencies
Includes `linux/types.h` and forward-declares `struct list_head`.

## Integration points
Used by tools code that sorts intrusive lists while sharing the kernel comparator signature.

## Risks
Linking fails if the corresponding `list_sort` implementation is not included. Comparator must obey ordering rules and handle list entries correctly.

## Test/build signals
Sort tests should include empty, singleton, already sorted, reverse, duplicate-key, and custom-private-data cases.
