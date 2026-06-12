# Research: sources/linux/lib/list_sort.c

## Purpose
This file implements stable in-place sorting for Linux `struct list_head` lists using an eager bottom-up mergesort tuned for kernel linked lists.

## Important APIs/Data Structures
- `list_sort(void *priv, struct list_head *head, list_cmp_func_t cmp)` is the exported API.
- `merge()` merges two null-terminated singly linked sorted runs while preserving stability.
- `merge_final()` performs the last merge and restores circular doubly linked `prev`/`next` pointers.
- `list_cmp_func_t` comparison callback receives caller-private data and two list nodes.

## Control Flow
- The sort returns immediately for empty or single-element lists.
- It temporarily converts the circular doubly linked list into null-terminated singly linked runs.
- As each input node is consumed, pending sorted sublists are merged according to bit transitions in a count value to maintain near-balanced runs.
- At end of input, pending lists are merged from smallest to largest and `merge_final()` rebuilds the final circular doubly linked list.

## Dependencies
- Includes compiler annotations, export, list_sort declarations, and list primitives.
- Depends on caller-supplied comparison correctness: antisymmetry and transitivity.

## Integration Points
- Generic library used by kernel subsystems needing stable sorting of intrusive lists.
- Comparison callback design lets users sort container structures via `list_entry()` without allocating arrays.

## Risks
- A bad comparator can produce incorrect ordering or violate stability expectations.
- The algorithm mutates `next`/`prev` links during sorting; concurrent readers or writers must be excluded by the caller.
- The implementation is subtle around count-bit merge scheduling, so performance or correctness changes need boundary-size testing.

## Test/Build Signals
- Build signal: `list_sort` exports successfully to modules.
- Runtime signal: list-sort tests should cover empty, singleton, duplicate-key stable ordering, reverse ordering, and large non-power-of-two counts.
