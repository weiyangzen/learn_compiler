# Research: sources/linux/fs/jfs/jfs_xtree.h

## Purpose
`jfs_xtree.h` defines the on-disk and in-memory extent tree record layout used by JFS regular files, symlinks with external data, and internal files such as the block map. It provides encoding helpers and prototypes for the extent tree manager implemented in `jfs_xtree.c`.

## Important APIs and Data Structures
`xad_t` is the 16-byte extent allocation descriptor. It stores a flag byte, a 40-bit logical offset split across `off1` and `off2`, and a packed `pxd_t loc` containing length and disk address. `struct xadlist` wraps arrays of XADs.

`struct xtheader` stores sibling links, B-tree flags, `nextindex`, `maxentry`, and the page self descriptor. `xtroot_t` is the inode-inline root with up to `XTROOTMAXSLOT` slots. `xtpage_t` is a metapage-backed tree page with up to `XTPAGEMAXSLOT` slots. Constants such as `XTENTRYSTART`, `XTROOTINITSLOT`, and `MAXXLEN` define layout limits.

The exported API prototypes are `xtLookup`, `xtInitRoot`, `xtInsert`, `xtExtend`, `xtUpdate`, `xtTruncate`, `xtTruncate_pmap`, and `xtAppend`.

## Control Flow
This header has no executable control flow. It establishes the field access contract used by callers and `jfs_xtree.c`: callers pass logical offsets and lengths in filesystem blocks, and the implementation uses `XADoffset`, `XADaddress`, and `XADlength` to construct records or `offsetXAD`, `addressXAD`, and `lengthXAD` to decode them.

## Dependencies
The header depends on `jfs_btree.h` for shared B-tree definitions and on `pxd_t` helpers for packed block descriptors. It also assumes Linux fixed-width endian types such as `__le32` and `__le64`.

## Integration Points
`jfs_xtree.c` is the direct implementation consumer. JFS namespace and resize code integrate through the prototypes: `namei.c` initializes roots and truncates zero-link objects, `symlink.c` uses inode operation structures for symlink data managed by xtree code elsewhere, and `resize.c` appends extents to the block map file.

## Risks
The layout is on-disk ABI. Changing slot sizes, flags, endian encoding, or max-entry constants would break compatibility. The 24-bit `MAXXLEN` limit drives split behavior in the implementation, so callers must expect large logical runs to be represented by multiple XADs.

## Test/Build Signals
Compile-time signals include all JFS xtree callers building against these prototypes and macros. Runtime confidence comes from mounting existing JFS volumes, reading files with old XAD layouts, writing extents beyond `MAXXLEN`, and running fsck-compatible inline-EA/root-slot transitions.
