# Research: sources/linux/fs/xfs/libxfs/xfs_bmap.h

## Purpose

`xfs_bmap.h` declares the public block-mapping interface for XFS inode forks. It defines the allocation context, mapping flags, special startblock values, extent-operation state flags, deferred bmap intent structures, validation hooks, and exported helpers for reading, writing, remapping, unmapping, shifting, splitting, querying, and converting inode mappings.

The header is the contract consumed by allocation, writeback, truncate, reflink/remap, attribute, realtime, deferred-operation, and btree code.

## Important APIs and Data Structures

- `struct xfs_bmalloca`: allocation work context used by the bmapi write path. It carries transaction/inode pointers, previous and current extent records, target offset/length, allocated block number, optional btree and incore extent cursors, extent count/logging state, allocation reservation details, EOF/conversion/delalloc flags, allocation datatype, and `XFS_BMAPI_*` flags.
- `XFS_BMAP_MAX_NMAP`: maximum number of mappings a bmapi call is expected to return in one operation.
- `XFS_BMAPI_*` flags:
  - `ENTIRE`: return full untrimmed extent.
  - `METADATA`: mapping is metadata rather than user data.
  - `ATTRFORK` / `COWFORK`: select attr or CoW fork; otherwise data fork is implied.
  - `PREALLOC`: create or preserve unwritten space.
  - `CONTIG`: require a single contiguous allocation.
  - `CONVERT`: convert written/unwritten state.
  - `ZERO`: zero newly allocated or converted blocks.
  - `REMAP`: map/unmap ownership without normal quota/refcount/free handling.
  - `NODISCARD`, `NORMAP`, `EXTSZALIGN`: tune free and allocation behavior.
- `DELAYSTARTBLOCK` and `HOLESTARTBLOCK`: sentinel values for delayed allocations and holes in returned mapping records.
- `BMAP_*` flags: internal state bits for extent insertion/deletion decisions, describing left/right contiguity, filling, delayed neighbors, valid neighbors, and fork identity.
- `struct xfs_bmap_intent`: deferred map/unmap intent containing type, fork, owner inode, optional group, and bmap record.
- `xfs_bmap_query_range_fn`: callback signature used by `xfs_bmap_query_all`.

## Control Flow

Fork selection is abstracted by `xfs_bmapi_aflag` and `xfs_bmapi_whichfork`, letting callers use bmapi flags rather than directly passing fork constants. Extent classification helpers distinguish real allocated extents from delayed allocations, holes, null startblocks, and unwritten extents.

Public mapping calls divide into read, write, remap, and unmap flows. `xfs_bmapi_read` maps existing extents and holes. `xfs_bmapi_write` allocates or converts mappings. `xfs_bmapi_remap` maps a known physical extent into a logical range. `xfs_bunmapi` and `xfs_bunmapi_range` remove extents, with `xfs_bunmapi_range` repeatedly finishing deferred frees between bounded batches.

Format and layout-management APIs support fork changes and file layout edits. `xfs_bmap_local_to_extents*` moves local-format data into remote extents. `xfs_bmap_add_attrfork` creates an attribute fork and adjusts existing data-fork storage if necessary. `xfs_bmap_collapse_extents`, `xfs_bmap_insert_extents`, and `xfs_bmap_split_extent` support hole-punch/collapse/insert style transformations.

Deferred bmap intent APIs let callers enqueue logical map/unmap work through `xfs_bmap_map_extent` and `xfs_bmap_unmap_extent`, then process one item with `xfs_bmap_finish_one`.

Validation APIs check raw or inode-relative extents and report bad records with fork-specific context.

## Dependencies

The header forward-declares `getbmap`, `xfs_bmbt_irec`, `xfs_ifork`, `xfs_inode`, `xfs_mount`, `xfs_trans`, `xfs_alloc_arg`, and `xfs_btree_cur`, so the contract is lightweight but assumes core XFS types from format, inode, transaction, btree, and allocation headers.

It depends on constants and helpers from the broader XFS type system, including fork IDs (`XFS_DATA_FORK`, `XFS_ATTR_FORK`, `XFS_COW_FORK`), extent states (`XFS_EXT_NORM`, `XFS_EXT_UNWRITTEN`), block and file offset typedefs, `isnullstartblock`, and inode/realtime helpers.

## Integration Points

`xfs_bmap.c` provides most definitions declared here. `xfs_bmap_btree.c` consumes allocation and fork helpers, particularly `xfs_bmapi_minleft`, `xfs_bmap_validate_extent`, and fork constants, while `xfs_bmap.c` consumes bmbt helpers from the companion btree header.

Callers outside this subset use the header to drive write allocation, read mapping, truncation, fallocate/collapse/insert, reflink/remap, CoW delalloc conversion, attribute fork creation, and deferred map/unmap replay. The `XFS_BMAPI_FLAGS`, `XFS_BMAP_EXT_FLAGS`, and `XFS_BMAP_INTENT_STRINGS` tables are also integration points for tracing and debug stringification.

## Risks

- Flag combinations encode important semantic restrictions; invalid combinations can skip accounting, expose stale data, or update the wrong fork.
- `DELAYSTARTBLOCK`, `HOLESTARTBLOCK`, and null startblocks are all distinct states. Confusing them can break allocation, returned maps, and delayed-reservation accounting.
- `struct xfs_bmalloca` is shared by many helper layers and contains both input parameters and mutable state; callers must initialize the fields expected by the path they enter.
- CoW fork mappings are intentionally limited and differ from data/attr fork accounting.
- The header exposes low-level mutation APIs, so callers must hold the documented locks and own transaction/logging responsibilities even when not stated in every prototype.

## Test and Build Signals

- The header itself has no tests, but its flags and string tables are observable through tracepoints and debug output.
- Build success depends on all prototypes matching definitions in `xfs_bmap.c` and companion btree code.
- Runtime validation is provided by the implementation via asserts, error injection, `xfs_bmap_validate_extent*`, and `xfs_bmap_complain_bad_rec`.
- Kmem cache lifecycle for deferred bmap intents is exported through `xfs_bmap_intent_init_cache` and `xfs_bmap_intent_destroy_cache`; initialization failures surface as `-ENOMEM`.
