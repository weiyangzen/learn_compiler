# Research: sources/linux/tools/perf/util/block-range.h

## Purpose
Declares the basic-block range model and iterator helpers used for block coverage and branch annotation.

## Important APIs/Data Structures
`struct block_range` is an rbtree node with inclusive address range, symbol pointer, target/branch flags, coverage counts, entry count, taken count, and prediction count. `struct block_range_iter` stores a start and end pointer for iterating a contiguous sequence. Public APIs are `block_range__find()`, `block_range__create()`, and `block_range__coverage()`.

## Control Flow
Inline helpers provide forward iteration through the rbtree: `block_range__next()` returns the next node, `block_range_iter()` returns the current node, `block_range_iter__next()` advances until the iterator's end node, and `block_range_iter__valid()` checks that both bounds exist.

## Dependencies
It depends on Linux rbtree and type headers plus a forward declaration of `struct symbol`.

## Integration Points
The header is used by annotation/report code that needs to construct non-overlapping block coverage ranges and walk the affected nodes after a block span is created.

## Risks
Iterator validity depends on `block_range__create()` returning both bounds. The inline iteration assumes the tree nodes remain alive and ordered while iteration occurs.

## Test/Build Signals
Build signal is successful use with Linux rbtree definitions. Runtime validation should cover iterator termination for single-node and multi-node ranges, plus invalid iterator handling after failed allocation.
