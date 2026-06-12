# Research: sources/linux/fs/nilfs2/btree.h

## Purpose
`btree.h` defines the public NILFS B-tree mapping interface and core layout constants for root and non-root B-tree nodes.

## Important APIs/data structures
- `struct nilfs_btree_path` is the per-level operation state used by insert/delete/propagation logic.
- `NILFS_BTREE_ROOT_NCHILDREN_MAX` computes inline root capacity from `NILFS_BMAP_SIZE`.
- `NILFS_BTREE_NODE_NCHILDREN_MAX()` and `_MIN()` compute non-root node capacity and minimum occupancy from block size.
- `NILFS_BTREE_KEY_MIN` and `_MAX` define full 64-bit key range.
- Public functions include `nilfs_btree_init()`, `nilfs_btree_convert_and_insert()`, `nilfs_btree_init_gc()`, and `nilfs_btree_broken_node_block()`.

## Control flow
The header allows the generic bmap layer to initialize normal or GC-specific B-tree operations. It also exposes direct-to-B-tree conversion so `direct.c` can hand gathered direct entries to the B-tree backend.

## Dependencies
It includes kernel `types`, `buffer_head`, and `list`, on-disk NILFS node definitions from `<linux/nilfs2_ondisk.h>`, and local `btnode.h` and `bmap.h`.

## Integration points
`btree.c` implements this contract. `direct.c` uses the conversion API. `gcinode.c` uses the node validation API. Inode and metadata code reach B-tree behavior through `struct nilfs_bmap_operations`.

## Risks
The capacity macros encode on-disk layout assumptions, including the extra pad in non-root nodes. Any mismatch with `struct nilfs_btree_node` or `NILFS_BMAP_SIZE` can corrupt tree layout. `nilfs_btree_path_cache` is declared extern, so global cache lifetime must be managed outside this file set.

## Test/build signals
Compile failures here usually indicate bmap or on-disk structure drift. Runtime tests should validate B-tree capacity boundaries: root-only trees, first non-root creation, node split/merge thresholds, and direct-to-B-tree conversion.
