# Research: sources/linux/kernel/bpf/range_tree.h

## Purpose
This header declares the BPF range tree interface and the `struct range_tree` roots used by the implementation.

## Important APIs/Data Structures
`struct range_tree` contains `it_root`, the cached interval-tree root, and `range_size_root`, the cached rb-tree root sorted by range size. Declared functions are `range_tree_init()`, `range_tree_destroy()`, `range_tree_clear()`, `range_tree_set()`, `is_range_tree_set()`, and `range_tree_find()`.

## Control Flow
There is no executable flow in the header. It defines a caller-owned object model where callers initialize the roots, mutate ranges through set/clear, query through find/is-set, and destroy to release all allocated range nodes.

## Dependencies
The header requires `struct rb_root_cached` to be declared by includers or prior includes. It is paired with `range_tree.c`.

## Integration Points
BPF arena code includes this header to allocate and free contiguous logical slots. The implementation depends on callers providing external locking.

## Risks
The header does not encode the external-locking requirement, so users must learn it from the implementation or higher-level arena code. Passing invalid ranges to the API can trigger arithmetic edge cases in the implementation.

## Test/Build Signals
Build signals are successful inclusion by arena and range-tree implementation files. Runtime coverage comes from tests of the C implementation and BPF arena allocation/free behavior.
