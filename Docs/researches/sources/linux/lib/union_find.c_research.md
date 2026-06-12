# Research: sources/linux/lib/union_find.c

## Purpose
This file implements a minimal disjoint-set union/find data structure with path compression and union by rank.

## Important APIs/Data Structures
The public functions are `uf_find()` and `uf_union()`. They operate on `struct uf_node`, whose required fields are `parent` and `rank` from `linux/union_find.h`.

## Control Flow
`uf_find()` follows parent pointers until it reaches a self-parent root, compressing the path by pointing each visited node to its grandparent. `uf_union()` finds both roots, returns if already equal, otherwise attaches the lower-rank root under the higher-rank root or increments rank when ranks are equal.

## Dependencies
The file depends only on `linux/union_find.h` for the node definition.

## Integration Points
Callers must initialize each node so `node->parent == node` and `rank` is valid before using the helpers. The implementation provides algorithmic primitives for any kernel code that needs equivalence-class merging.

## Risks
There is no locking or validation; concurrent callers must serialize access and corrupted parent pointers can loop indefinitely. The functions are not exported in this file, so linkage depends on how the object is built into the kernel.

## Test/Build Signals
Build success verifies the header contract. Runtime correctness is visible through root identity after unions and shallower parent chains after finds.
