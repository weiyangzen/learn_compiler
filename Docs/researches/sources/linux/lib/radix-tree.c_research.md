# Research: sources/linux/lib/radix-tree.c

## Purpose
`radix-tree.c` implements the legacy radix tree and IDR backing operations on top of XArray-era node conventions, including lookup, insertion, deletion, tags, iteration, preloading, and initialization.

## Important APIs/Data Structures
- `radix_tree_node_cachep` is the slab cache for tree nodes.
- Per-CPU `radix_tree_preloads` store preallocated nodes for nonblocking insert paths.
- Public radix APIs include preload, insert, lookup, replace, tag set/clear/get, iteration chunking, gang lookup, delete, and tagged checks.
- IDR support includes `idr_preload()`, `idr_get_free()`, and `idr_destroy()`.

## Control Flow
Insertion extends the tree height as needed, allocates branch nodes from the slab or preload pool, and installs the item in the computed slot. Lookup descends internal nodes, handles retry markers, and can return either the item or slot. Replace updates counts and value-entry accounting, then prunes empty nodes. Tag operations propagate bits between leaves, internal nodes, and root flags. Iteration finds the next populated or tagged chunk. Deletion clears tags or marks IDR slots free, removes the entry, and shrinks/prunes empty nodes.

## Dependencies
The code depends on radix tree and IDR public headers, XArray internal entry conventions, RCU, per-CPU local locks, slab caches, CPU hotplug, bitmaps, kmemleak, and the local `radix-tree.h`.

## Integration Points
Legacy kernel users of radix trees and IDRs rely on this file for sparse indexed storage. XArray shares node-cache and RCU free helpers through the local header. CPU hotplug cleanup frees per-CPU preload pools.

## Risks
Writers require external synchronization; RCU readers must tolerate retry entries and lifetime rules. Preload users must pair preload sections with the corresponding unlock/end path from the public API. Tag propagation bugs can hide entries from tagged scans. IDR mode has special NULL/free-slot accounting that differs from normal radix trees.

## Test/Build Signals
Useful tests include inserting at high indices, root extension/shrink, direct-root to node transitions, lookup-slot replacement, tag propagation, gang lookup, iterator deletion, IDR free-slot allocation, preload exhaustion, and CPU-dead preload cleanup. Build must initialize the slab cache through `radix_tree_init()`.

