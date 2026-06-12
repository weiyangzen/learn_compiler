# Research: sources/linux/fs/xfs/libxfs/xfs_da_btree.h

## Purpose
Declares the shared directory/attribute btree contract for XFS. The header defines geometry, operation arguments, search state, in-core node headers, operation flags, logging range helpers, and exported APIs for btree modification, lookup, hashing, block allocation, and buffer IO.

## Important APIs/Data Structures
- `struct xfs_da_geometry` captures per-fork block geometry: da block size, fsblock count, header sizes, node/leaf/free capacities, logical offsets, and maximum extents.
- `struct xfs_da_args` is the central operation context for dirent and xattr operations, carrying names, values, inode/trans pointers, hash, fork selector, owner, block indexes, remote value metadata, and compare result.
- `enum xfs_dacmp` distinguishes different, exact, and case-insensitive matches.
- `XFS_DA_OP_*` flags describe lookup/add/replace/recovery/logging modes such as `JUSTCHECK`, `ADDNAME`, `OKNOENT`, and `CILOOKUP`.
- `struct xfs_da_state_blk`, `struct xfs_da_state_path`, and `struct xfs_da_state` model btree paths, alternate paths, split extras, and per-operation traversal state.
- `struct xfs_da3_icnode_hdr` abstracts v2/v3 node headers and points to the on-disk btree entry array.
- `XFS_DA_LOGOFF` and `XFS_DA_LOGRANGE` compute byte ranges for transaction logging.

## Control Flow
The header does not implement runtime control flow, but it establishes the call graph shape: callers allocate an `xfs_da_state`, perform lookup or format-specific leaf work, call split or join helpers when tree shape changes, and use buffer/allocation helpers to access fork blocks. `xfs_da_args` flows through all these layers so that low-level code can log through the current transaction and can interpret block geometry without direct global lookups.

## Dependencies
- Forward-declares core XFS objects such as `xfs_inode` and `xfs_trans`; concrete definitions come from implementation includes.
- Uses types defined by XFS format headers, including `xfs_dablk_t`, `xfs_dahash_t`, `xfs_ino_t`, `xfs_extlen_t`, `xfs_buf`, and `xfs_mount`.
- Exposes `xfs_da_state_cache`, which must be initialized and destroyed by surrounding XFS cache setup code.

## Integration Points
- Included by directory APIs in `xfs_dir2.h` and by implementations that manipulate dir2/attr btrees.
- `xfs_da_geometry` instances are attached to `xfs_mount` for directory and attribute forks by mount setup code.
- `xfs_da_args` is the bridge between public directory/xattr operations and lower-level btree, leaf, and bmap helpers.
- Buffer helpers declared here are used by dir leaf/block/data code and attr code to map logical da blocks into metadata buffers.

## Risks
- `xfs_da_args` is mutable across transaction rolls and layered calls; stale transaction pointers or wrong `whichfork` values can direct IO to the wrong fork.
- Geometry fields must match on-disk v2/v3 format sizes; incorrect header sizes change node capacity and pointer arithmetic.
- `XFS_DA_NODE_MAXDEPTH` bounds stack-like path arrays; code depending on deeper trees would overrun or fail assertions.
- Operation flags influence error handling, case-insensitive lookup, recovery, and logging semantics, so flag combinations must be set deliberately.

## Test/Build Signals
- Header consistency is checked by compiling directory, attribute, bmap, and verifier code that consumes these declarations.
- Runtime signals come from directory and xattr operations spanning shortform, block, leaf, and node formats.
- Debug builds exercise assertions around path depth, node magic, and operation state.
