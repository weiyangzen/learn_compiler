# Research: sources/linux/include/linux/list_sort.h

## Purpose
Declares the kernel linked-list sorting API for `struct list_head` lists.

## Important APIs/Data Structures
Defines `list_cmp_func_t`, a comparator taking caller-private data and two list nodes, with nonnull annotations on the node arguments. Declares `list_sort(void *priv, struct list_head *head, list_cmp_func_t cmp)`.

## Control Flow
The implementation is outside this header. The intended flow is that a caller provides a list head and comparator, and `list_sort` reorders list links in-place according to comparator results.

## Dependencies
Includes `linux/types.h` and forward-declares `struct list_head`, keeping this header light for users that only need the prototype.

## Integration Points
Any subsystem using intrusive `list_head` queues can sort them without converting to arrays. The `priv` pointer provides context such as sort keys or ordering policy.

## Risks
Comparators receive list nodes, not containing objects; callers must use `list_entry` correctly. Comparators must be stable enough for list sorting semantics and must not mutate list links while sorting.

## Test/Build Signals
Compiler nonnull diagnostics can catch null comparator node misuse in some builds. Functional tests should validate sorted order, duplicate-key behavior, and preservation of all nodes after sorting.
