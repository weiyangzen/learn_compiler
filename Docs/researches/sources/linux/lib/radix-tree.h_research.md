# Research: sources/linux/lib/radix-tree.h

## Purpose
`radix-tree.h` is a private helper header shared by radix tree and XArray internals for node cache access and RCU node freeing.

## Important APIs/Data Structures
- It forward-declares `struct kmem_cache` and `struct rcu_head`.
- It declares exported internal variable `radix_tree_node_cachep`.
- It declares `radix_tree_node_rcu_free()`.

## Control Flow
The header contains declarations only. Runtime behavior is implemented in `radix-tree.c`, where nodes are returned to the slab cache after an RCU grace period.

## Dependencies
It depends on the surrounding implementation including concrete definitions of `struct kmem_cache`, `struct rcu_head`, and radix tree node layout.

## Integration Points
XArray internals can include this header to share the same node slab cache and freeing routine rather than duplicating allocation infrastructure.

## Risks
Because this is a private header, exposing it to unrelated code would couple users to internal radix/XArray memory-management details. The declarations must stay synchronized with the implementation symbols in `radix-tree.c`.

## Test/Build Signals
Build signals are link-time resolution of `radix_tree_node_cachep` and `radix_tree_node_rcu_free()` for any internal users. RCU free behavior is validated through radix tree and XArray deletion tests.

