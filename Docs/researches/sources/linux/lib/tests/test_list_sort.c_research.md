# Research: sources/linux/lib/tests/test_list_sort.c

## Purpose
This KUnit file validates `list_sort()` on a deliberately sized linked list, checking sorted order, list integrity, element identity, poison fields, and stability for equal values.

## Important APIs/Data Structures
`struct debug_el` embeds `struct list_head` plus guard fields, a sortable `value`, and insertion `serial`. `TEST_LIST_LEN` is chosen as `512 + 128 + 2` to exercise specific internal list-sort merge patterns. The comparator `cmp()` calls `check()` to verify both compared elements still match the allocation table and guard values.

## Control Flow
The test allocates an array of element pointers in `test->priv`, then allocates and appends `TEST_LIST_LEN` elements with random values in a reduced range to force duplicates. It sorts with `list_sort(test, &head, cmp)`, walks the list, verifies bidirectional links, asserts nondecreasing comparator output, checks stable ordering for equal values by `serial`, and confirms the final count is unchanged.

## Dependencies
The file depends on KUnit managed allocation, `linux/list_sort.h`, list primitives, random helpers, and module metadata.

## Integration Points
It registers suite `list_sort`. The comparator uses the KUnit test pointer as private data, matching the `list_sort()` comparator contract.

## Risks
A broken sort can corrupt list links, lose elements, duplicate phantom elements, overwrite surrounding object fields, or lose stability. Random values add coverage but remain bounded so equality cases are common.

## Test/Build Signals
Passing KUnit execution shows `list_sort()` preserves all elements, maintains list structure, sorts by comparator result, and preserves original order among equivalent elements.
