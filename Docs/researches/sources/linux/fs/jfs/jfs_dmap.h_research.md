# Research: sources/linux/fs/jfs/jfs_dmap.h

## Purpose
This header defines the JFS block allocation map geometry, on-disk and in-memory allocation map structures, conversion macros, and exported allocator interface.

## Important APIs/Data Structures
Important constants include `BPERDMAP`, `LPERDMAP`, `CTLTREESIZE`, `LPERCTL`, `MAXAG`, `NOFREE`, `BMAPBLKNO`, and maximum map-size levels. Structures include `struct dmaptree`, `struct dmap`, `struct dmapctl`, `union dmtree`, `struct dbmap_disk`, `struct dbmap`, and `struct bmap`. It also declares allocator APIs such as `dbMount`, `dbFree`, `dbUpdatePMap`, `dbAlloc`, `dbReAlloc`, `dbSync`, `dbExtendFS`, and `dbDiscardAG`.

## Control Flow
There is no runtime control flow, but the macros encode allocator navigation: `BLKTODMAP`, `BLKTOL0`, `BLKTOL1`, and `BLKTOCTL` map disk blocks to allocation-map file pages; `BMAPSZTOLEV` chooses control-tree height; `BLKTOAG` and `AGTOBLK` convert between blocks and allocation groups; `BLKSTOL2`, `NLSTOL2BSZ`, `LITOL2BSZ`, and `BUDSIZE` support buddy calculations.

## Dependencies
The header includes `jfs_txnmgr.h` for transaction-related declarations in public prototypes. It relies on JFS superblock fields for some macros and on endian integer types for on-disk structures.

## Integration Points
`jfs_dmap.c` implements the declarations and uses all geometry definitions. `file.c` uses `BLKTOAG` for active allocation group tracking. `ioctl.c` and `jfs_discard.c` rely on trim-related declarations. Extent and resize code call the allocation APIs declared here.

## Risks
Macro arithmetic assumes valid shifts and map geometry; corrupted or unvalidated bmap fields can make conversions unsafe. On-disk structure layouts are ABI-sensitive and use endian fields that must be converted in implementation code. `struct bmap` exposes mutable counters and active AG state shared by allocation and file-open logic.

## Test/Build Signals
Builds should catch prototype drift across allocation users. Runtime validation should include allocation near dmap/control-page boundaries, maximum AG counts, partial final AGs, filesystem resizing, and discard range conversion.
