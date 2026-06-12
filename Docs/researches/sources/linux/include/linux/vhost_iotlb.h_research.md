# Research: sources/linux/include/linux/vhost_iotlb.h

## Purpose
Defines the vhost IOTLB interval-tree data structures and lookup APIs used to translate guest IOVA ranges for vhost and vDPA-like devices.

## Important APIs/Data Structures
Important structures are `vhost_iotlb_map`, containing start/last address, size, address, permissions, opaque pointer, and interval-tree node, and `vhost_iotlb`, containing root, list, limit, count, and flags. APIs add, delete, allocate, free, reset, and iterate mappings with `vhost_iotlb_itree_first` and `vhost_iotlb_itree_next`.

## Control Flow
A vhost user or kernel path allocates an IOTLB, adds mappings as memory regions become available, queries overlapping ranges during DMA translation, deletes ranges on unmap, and resets or frees the table during teardown.

## Dependencies
Includes `linux/interval_tree_generic.h`. It depends on interval-tree mechanics and vhost memory-management code for synchronization and permission enforcement.

## Integration Points
Used by vhost, vhost-vdpa, and vDPA mapping code that needs efficient IOVA range lookup and invalidation.

## Risks
Overlapping or stale mappings can translate DMA to incorrect memory. Permission bits must be checked by users of the lookup result. The map limit and retire flag affect resource management under churn.

## Test/Build Signals
Build signals include vhost and vDPA users. Runtime tests should cover overlapping range lookup, add/delete/reset, permission enforcement, limit handling, unmap races, and teardown with outstanding references.
