# Research: sources/gcc/libiberty/partition.c

## Purpose
This file implements a compact partition/disjoint-set abstraction for consecutive integers. It supports creating singleton classes, unioning two classes, destroying the partition, and printing the resulting equivalence classes in a stable sorted form.

## Important APIs/data structures
- `partition_new` allocates a `struct partition_def` sized for `num_elements`.
- `partition_union` merges the classes containing two elements and returns the canonical class element.
- `partition_delete` frees the partition.
- `partition_print` renders classes to a `FILE *`.
- The core structure is the `partition_elem` array embedded after `partition_def`; each element stores `class_element`, `next`, and `class_count`.

## Control flow
Construction initializes each element as a one-element circular list. `partition_union` first checks whether both elements are already in the same class, then swaps representatives so the shorter class is scanned and relabeled, updates the winner’s `class_count`, rewrites `class_element` across the losing circular list, and splices the two circular lists together. `partition_print` uses a temporary `done` bitmap and a scratch integer buffer, walks each unprinted class through its circular list, sorts the collected members with `qsort`, and prints them in `(a b c)` form inside an outer `[...]`.

## Dependencies
The file relies on `libiberty.h`, `partition.h`, `xmalloc`, standard `free`, `memset`, `qsort`, and stdio output functions.

## Integration points
It is a leaf utility for passes that need equivalence classes over dense integer IDs. The API expects callers to manage element-number validity themselves; there are no bounds checks on `elem1` or `elem2`.

## Risks
This is not a classic union-find with path compression; unions are efficient enough for linked-class merges but class membership updates still walk the entire smaller class. Canonical-element choice is tied to the first argument after possible swapping, so callers must not assume canonical representatives are stable across different union orders. Invalid indices will corrupt memory.

## Test/build signals
There are no in-file tests or debug mains. The file is simple and portable, with feature-gated includes for `stdlib.h` and `string.h`, which suggests it is expected to build across older hosts as part of libiberty rather than as a standalone unit.
