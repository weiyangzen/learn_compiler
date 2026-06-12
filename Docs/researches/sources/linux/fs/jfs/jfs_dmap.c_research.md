# Research: sources/linux/fs/jfs/jfs_dmap.c

## Purpose
This file implements the JFS aggregate block allocation map. It mounts and syncs the in-memory bmap descriptor, allocates and frees blocks, maintains working and persistent bitmaps, updates multi-level dmap control trees, supports allocation-group policy, handles filesystem extension, and provides the free-space walk used by discard/TRIM.

## Important APIs/Data Structures
Public functions include `dbMount`, `dbUnmount`, `dbSync`, `dbFree`, `dbUpdatePMap`, `dbNextAG`, `dbAlloc`, `dbReAlloc`, `dbAllocBottomUp`, `dbExtendFS`, `dbFinalizeBmap`, `dbMapFileSizeToMapSize`, and `dbDiscardAG`. Internal helpers manage dmap operations (`dbAllocDmap`, `dbFreeDmap`, `dbAllocBits`, `dbFreeBits`), control tree propagation (`dbAdjCtl`, `dbSplit`, `dbBackSplit`, `dbJoin`, `dbAdjTree`), search (`dbFindCtl`, `dbFindLeaf`, `dbFindBits`), initialization (`dbInitDmap`, `dbInitDmapTree`, `dbInitTree`, `dbInitDmapCtl`), and validation (`check_dmapctl`). The core structures are `struct bmap`, `struct dmap`, `struct dmapctl`, and their binary-buddy summary trees.

## Control Flow
`dbMount` reads the on-disk `dbmap_disk`, validates geometry, allocates `struct bmap`, and attaches it to the superblock. `dbAlloc` computes a log2 request size, tries hint-adjacent allocation, near-hint allocation, same-dmap allocation, same-AG allocation, preferred-AG allocation, and finally anywhere allocation. `dbFree` frees ranges dmap by dmap and optionally issues online discard. Dmap-level updates change bitmap words, adjust the local summary tree, then bubble root changes through control pages. `dbUpdatePMap` updates the persistent map under transaction/log sync metadata. `dbDiscardAG` temporarily allocates free extents in an AG, discards them, then frees them again.

## Dependencies
The implementation depends on JFS incore/superblock structures, metapage I/O, inode read/write locks, transaction log structures, endian helpers, allocation group counters, discard helpers, and debug/error reporting.

## Integration Points
Extent allocation and truncation code call `dbAlloc`, `dbReAlloc`, and `dbFree`. Transaction commit code calls `dbUpdatePMap` to persist allocation state. Mount/unmount paths call `dbMount`, `dbSync`, and `dbUnmount`. Resize code uses `dbExtendFS`, `dbFinalizeBmap`, and `dbMapFileSizeToMapSize`. FITRIM and online discard integrate through `dbDiscardAG` and `jfs_issue_discard`.

## Risks
This file has high corruption risk because the working bitmap, persistent bitmap, local dmap tree, upper control trees, free counts, and AG statistics must remain synchronized. Error backout for multi-dmap allocation can leak blocks if metapage I/O fails. `check_dmapctl` catches some malformed control pages, but dmap tree and bitmap consistency still depend on careful updates. Locking is split between inode dmap locks and `db_bmaplock`; ordering must remain stable. Discard deliberately mutates allocation state to identify free extents, making failure paths sensitive.

## Test/Build Signals
Tests should cover mount validation of bad bmap geometry, single-dmap and multi-dmap allocation/free, hint and preferred-AG policy, persistent-map transaction updates, no-space behavior, filesystem extension, trim with and without online discard, and fault injection in metapage reads/writes to exercise backout and corruption reporting.
