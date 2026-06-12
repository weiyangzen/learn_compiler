# Research: sources/linux/tools/lib/list_sort.c

## Purpose
Implements stable sorting for Linux circular doubly linked lists using an in-place merge-sort variant.

## Important APIs/Data Structures
Exports `list_sort(void *priv, struct list_head *head, list_cmp_func_t cmp)`. Internal helpers are `merge` for null-terminated intermediate lists and `merge_final` for the final merge plus restoration of `prev` links and the circular head.

## Control Flow
`list_sort` detaches the circular list into a singly linked chain, then incrementally merges pending runs using a binary-counter-like strategy described in comments. Equal elements choose the left run to preserve stability. The final pass merges remaining runs and rebuilds `prev` pointers and the head links.

## Dependencies
Uses `linux/list.h`, `linux/list_sort.h`, `linux/compiler.h`, and `linux/export.h`; exports the symbol with `EXPORT_SYMBOL`.

## Integration Points
Shared by tools code needing the same list sorting behavior as the kernel. Callers supply comparison callbacks and optional private context.

## Risks
The comparator contract is critical; inconsistent ordering can corrupt expectations or loop behavior. The algorithm temporarily breaks `prev` links and circularity, so interruption or misuse during sort is unsafe. Empty and single-item lists must remain valid.

## Test/Build Signals
Tests should cover empty, one-element, already sorted, reverse sorted, duplicate-key stability, large odd-sized lists, comparator private data, and post-sort circular `next`/`prev` integrity.
