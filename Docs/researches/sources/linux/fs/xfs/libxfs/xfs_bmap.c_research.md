# Research: sources/linux/fs/xfs/libxfs/xfs_bmap.c

## Purpose

`xfs_bmap.c` is the main XFS block-mapping implementation for inode forks. It maps logical file offsets to filesystem blocks, allocates missing blocks, converts delayed allocations to real extents, converts written/unwritten extent state, unmaps ranges, remaps shared extents, shifts/splits extents, and records deferred bmap intents. It also handles fork format transitions among local, extent-list, and btree forms.

The file maintains the invariant that the incore extent list, on-disk fork format, bmap btree records, inode block counters, quota accounting, reverse mappings, and refcount/CoW metadata all move together.

## Important APIs and Data Structures

- `struct xfs_bmalloca`: central allocation context carrying transaction, inode, neighbor extents, cursor state, target offset/length, allocation accounting, minleft, EOF/conversion flags, allocation datatype, and `XFS_BMAPI_*` flags.
- `xfs_bmapi_read`: read-only logical-to-physical mapping. It returns real, unwritten, delayed, or hole mappings without allocating.
- `xfs_bmapi_write`: mapping plus allocation/conversion front door. It handles holes, delayed allocations, unwritten conversion, extent merging, btree conversion, and returned map coalescing.
- `xfs_bunmapi` / internal `__xfs_bunmapi`: remove mappings over a file range, with optional extent-count limiting and remap mode.
- `xfs_bmapi_remap`: map a caller-specified physical extent into a hole, mainly for reflink/remap workflows.
- `xfs_bmapi_convert_delalloc`: convert delalloc backing a byte offset into real blocks and return an `iomap`.
- `xfs_bmap_add_extent_hole_real`, `xfs_bmap_add_extent_delay_real`, `xfs_bmap_add_extent_unwritten_real`: state-machine helpers that insert or convert extents and merge with left/right neighbors.
- `xfs_bmap_del_extent_delay`, `xfs_bmap_del_extent_cow`, `xfs_bmap_del_extent_real`: deletion helpers for delayed, CoW, and real extents.
- `xfs_bmap_extents_to_btree` and `xfs_bmap_btree_to_extents`: fork format conversion helpers.
- `xfs_bmap_map_extent`, `xfs_bmap_unmap_extent`, `xfs_bmap_finish_one`: deferred bmap intent API.
- `xfs_bmap_validate_extent_raw`, `xfs_bmap_validate_extent`, `xfs_bmap_complain_bad_rec`: record validation and error reporting.
- `xfs_trim_extent`, `xfs_bmap_first_unused`, `xfs_bmap_last_before`, `xfs_bmap_last_offset`, `xfs_bmap_query_all`: utility/query interfaces.

## Control Flow

Mount-time and format setup starts with `xfs_bmap_compute_maxlevels`, which computes maximum bmap btree height per fork from maximum extent counts and minimum records per btree level. Attribute fork setup uses `xfs_bmap_add_attrfork`, which selects a fork offset, initializes an attr fork, and may convert the data fork from local or extents form so both forks fit in the inode.

Read mapping enters `xfs_bmapi_read`. It validates lock state, fork format, shutdown state, and error injection; reads btree extents into the incore extent cache if needed; then walks the extent list. Gaps produce `HOLESTARTBLOCK` records, delayed allocations are normalized to `DELAYSTARTBLOCK`, and real records are trimmed to the requested range unless `XFS_BMAPI_ENTIRE` is set.

Write mapping enters `xfs_bmapi_write`. The loop locates the current extent at `bno`; if the range is a hole or delayed allocation it calls `xfs_bmapi_allocate`; otherwise it may convert written/unwritten state through `xfs_bmapi_convert_unwritten`. Allocation chooses metadata, user-data, realtime, filestream, EOF, stripe, and extent-size-hint behavior before inserting the result through the hole/delalloc helpers. After the loop, the fork may be collapsed from btree to extent format, logs are filtered for the final fork format, and returned maps are validated in debug builds.

Extent insertion/conversion helpers compute `BMAP_*` state bits describing whether the new range fills the left/right side of an existing extent, whether neighboring records are valid, delayed, and physically/logically contiguous, and whether realtime group boundaries allow merging. Each switch case updates the incore extent list first, then mirrors the mutation in the bmbt cursor if present. Successful real allocation also updates reverse mappings unless `XFS_BMAPI_NORMAP` suppresses it.

Unmapping walks backward from the range end in `__xfs_bunmapi`, clips the current extent to the requested deletion range, and dispatches to delayed or real deletion. Realtime extents receive special treatment: partial realtime extent deletion may be skipped or converted to unwritten to avoid freeing sub-rt-extent fragments. Real deletions remove reverse mappings, update refcount for reflink data, schedule extent frees, decrement inode block counts, and adjust quota unless remap mode suppresses ownership changes.

Shift and split APIs are file-layout operations. `xfs_bmap_collapse_extents` left-shifts extents and can merge with the preceding extent. `xfs_bmap_insert_extents` right-shifts extents and validates no overlap with the next extent. `xfs_bmap_split_extent` splits one real extent into two at a requested file offset. All three keep incore extent records, btree records, and rmap entries synchronized.

Deferred bmap intents are created by `__xfs_bmap_add` for real data/attr fork extents only. `xfs_bmap_finish_one` replays a map intent with `xfs_bmapi_remap` or an unmap intent with `__xfs_bunmapi(..., XFS_BMAPI_REMAP, 1)`.

## Dependencies

The file includes XFS mount, inode, transaction, allocation, btree, bmap btree, realtime, quota, rmap, refcount, AG reservation, iomap, health, bmap item, symlink, inode utility, rtgroup, and zone allocation headers. Important external subsystems visible from calls are:

- generic btree operations through `xfs_btree_*` and bmap-btree cursor initialization from `xfs_bmap_btree.c`;
- incore extent list manipulation through `xfs_iext_*`;
- allocation through `xfs_alloc_vextent_*`, filestream selection, realtime allocation/free, and free-extents-deferred APIs;
- transaction and logging through `xfs_trans_*`, inode log flags, deferred operation finishing, and kmem caches;
- quota accounting through `xfs_trans_mod_dquot_byino`, quota reserve/unreserve helpers, and delayed-block counters;
- reverse mapping and reflink accounting through `xfs_rmap_*` and `xfs_refcount_*`;
- iomap conversion through `xfs_bmbt_to_iomap` for delalloc conversion output;
- corruption handling through `XFS_IS_CORRUPT`, `xfs_bmap_mark_sick`, verifier errors, warnings, and forced shutdown in debug checks.

## Integration Points

This file is the primary implementation behind declarations in `xfs_bmap.h`. It relies on `xfs_bmap_btree.c` for record packing, cursor allocation, btree block allocation/free, btree root resizing, and verifier ops. Higher-level XFS writeback, iomap, reflink, truncation, attribute, directory, symlink, and deferred-operation code call into these APIs to manage inode mappings.

The incore fork format is a major integration boundary. Local fork conversion uses caller-supplied formatters, for example symlink and directory conversion helpers. Extent and btree formats share the incore extent cache, but btree format also requires cursor-backed updates and root logging.

Deferred bmap intents integrate with `xfs_bmap_item` and the transaction defer mechanism. They let other subsystems record logical map/unmap changes while preserving ordering with reverse mapping, refcount, and free-space updates.

## Risks

- The extent-update helpers are dense state machines; errors in `BMAP_*` state selection can corrupt logical ordering, physical contiguity, extent counts, or btree contents.
- Delayed allocation accounting is subtle because `br_startblock` encodes indirect-block reservation in null-startblock values, and splits must redistribute that reservation without over-crediting free space.
- Format conversion must not lose synchronization between `if_nextents`, `if_broot`, `if_format`, incore extents, btree records, and inode log flags.
- Realtime extents and realtime groups impose alignment and group-boundary constraints that differ from data-device allocations.
- CoW fork behavior intentionally differs from data/attr forks: it is incore-only for quota until remap and cannot use bmap btrees.
- Error paths often leave transactions dirty and intentionally log inode state; missing logs could hide corruption or break recovery ordering.
- `XFS_BMAPI_REMAP`, `XFS_BMAPI_NORMAP`, and `XFS_BMAPI_NODISCARD` suppress normal accounting or cleanup paths and must only be used by callers that perform equivalent work elsewhere.

## Test and Build Signals

- Debug builds activate `ASSERT` checks, leaf extent ordering checks, return-map validation, duplicate pointer checks, and many corruption assertions.
- Error injection sites include `XFS_ERRTAG_BMAPIFORMAT`, `XFS_ERRTAG_BMAP_ALLOC_MINLEN_EXTENT`, and `XFS_ERRTAG_BMAP_FINISH_ONE`.
- Tracepoints include bmap unmap, deferred bmap, read extent, and allocation/stat counters such as `xs_blk_mapr`, `xs_blk_mapw`, `xs_blk_unmap`, `xs_add_exlist`, and `xs_del_exlist`.
- Runtime corruption signals are `-EFSCORRUPTED`, sick-state marking, verifier warnings, and in debug leaf-check failures a forced shutdown.
- Build dependencies require the bmap intent kmem cache (`xfs_bmap_intent_init_cache`) and bmbt cursor/cache support from `xfs_bmap_btree.c`.
