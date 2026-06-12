# Research: sources/linux/fs/jffs2/readinode.c

## Purpose
`readinode.c` reconstructs an inode from raw node references. It reads dirent and inode nodes, lazily validates unchecked data CRCs, resolves overlapping data-node versions, builds the final fragment tree, handles special inode metadata, and clears inode-owned in-memory structures.

## Important APIs And Data Structures
- Public APIs: `jffs2_do_read_inode()`, `jffs2_do_crccheck_inode()`, and `jffs2_do_clear_inode()`.
- Internal state uses `struct jffs2_readinode_info`, `struct jffs2_tmp_dnode_info`, rbtrees for temporary data nodes and version ordering, `struct jffs2_full_dnode`, and `struct jffs2_full_dirent`.
- Important helpers include `check_node_data()`, `jffs2_add_tn_to_tree()`, `jffs2_build_inode_fragtree()`, `read_direntry()`, `read_dnode()`, `read_unknown()`, and `jffs2_get_inode_nodes()`.

## Control Flow
`jffs2_do_read_inode()` obtains or creates the inode cache, waits if another path is checking or garbage-collecting the inode, and moves the cache to `INO_STATE_READING`. The root inode is special-cased if no on-medium node exists.

`jffs2_get_inode_nodes()` walks the inode cache raw-node list under `erase_completion_lock`, reading each valid node header and dispatching by nodetype. Dirents are CRC-checked, copied into full-dirent structures, and sorted into `rii->fds`. Data nodes are wrapped as temporary dnodes, then inserted into a rbtree where newer versions can obsolete older overlapping ranges after CRC validation.

Unchecked write-buffered data nodes may have only a partial data CRC checked during the initial node read; `check_node_data()` completes the CRC when a node is proven relevant. Valid unchecked nodes move accounting from `unchecked_size` to `used_size` and become `REF_PRISTINE` or `REF_NORMAL`.

`jffs2_build_inode_fragtree()` consumes the temporary tree from the end, sorts overlapping groups by version, validates live nodes, and adds accepted full dnodes to the final inode fragment tree. `jffs2_do_read_inode_internal()` then reads the latest raw inode header, applies directory mctime correction, truncates regular files to latest `isize`, caches symlink targets, and moves block/char/symlink metadata nodes out of the fragtree when required.

`jffs2_do_clear_inode()` deletes xattrs, marks deleted metadata/fragments obsolete, frees dirents, and returns the inode cache to absent or deletes it when no nodes remain.

## Dependencies
- Uses flash reads, CRC32, MTD point/unpoint optimization, rbtree helpers, fragment helpers, xattr hooks, and raw-node accounting helpers.
- Depends on `jffs2_mark_node_obsolete()` from `nodemgmt.c` for invalid or superseded nodes.
- Depends on scanner-created inode caches and raw-node lists from `scan.c` or `summary.c`.

## Integration Points
- VFS inode instantiation declared in `os-linux.h` calls into this reconstruction path.
- `read.c` relies on the resulting `f->fragtree`, `f->metadata`, `f->dents`, and symlink `f->target`.
- GC uses `jffs2_do_crccheck_inode()` to force validation before collecting unchecked nodes.
- Xattr cleanup/check hooks integrate through `jffs2_xattr_*` calls.

## Risks
- Overlap resolution depends on version ordering and correct CRC timing; bugs can discard good data or keep stale ranges.
- The code carefully avoids holding stale obsolete refs without `erase_completion_lock`; changing that discipline risks use-after-free when erase completes.
- Symlink target caching allocates based on compressed size and enforces `JFFS2_MAX_NAME_LEN`; malformed nodes can fail inode read.
- Special inode types are expected to have exactly one data node; deviations return `-EIO`.
- Several error paths free temporary rbtrees and dirent lists; missed cleanup would leak memory during mount/read failures.

## Test And Build Signals
- Tests should cover overlapping data nodes, duplicate versions from GC, unchecked NAND nodes, bad node/data/name CRCs, missing root inode, symlink target caching, and special device inode reconstruction.
- Build coverage should include write-buffered and non-write-buffered configurations, summary-enabled mounts, and xattr-enabled builds.
- Runtime signals include `JFFS2_WARNING`/`JFFS2_ERROR` messages for absent inodes, CRC failures, strange inode states, truncation mismatches, and special inode invariants.
