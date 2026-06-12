# Research: sources/linux/fs/xfs/libxfs/xfs_da_btree.c

## Purpose
Implements the shared XFS directory/attribute btree engine for hashed-name trees. The file handles state allocation, v2/v3 node header conversion and verification, btree lookup, split and join repair, sibling linking, hash propagation, logical block allocation/removal, and buffer mapping for directory and attribute forks.

## Important APIs/Data Structures
- `xfs_da_state_alloc`, `xfs_da_state_free`, and `xfs_da_state_reset` manage large per-operation search/split state from `xfs_da_state_cache`.
- `xfs_da3_node_hdr_from_disk` and `xfs_da3_node_hdr_to_disk` normalize v2 and CRC-enabled v3 node headers into `struct xfs_da3_icnode_hdr`.
- `xfs_da3_node_create`, `xfs_da3_node_read`, and `xfs_da3_node_read_mapped` create and read internal btree nodes with `xfs_da3_node_buf_ops` verification.
- `xfs_da3_split`, `xfs_da3_join`, `xfs_da3_fixhashpath`, and `xfs_da3_node_lookup_int` are the core tree modification and search APIs used by directory leaf/node and attribute leaf/node code.
- `xfs_da_grow_inode`, `xfs_da_grow_inode_int`, and `xfs_da_shrink_inode` allocate and remove logical da blocks through the bmap layer.
- `xfs_da_get_buf`, `xfs_da_read_buf`, and `xfs_da_reada_buf` translate da block numbers to buffer maps and acquire metadata buffers.
- `xfs_da_hashname` and `xfs_da_compname` provide the default hash and exact-name comparison policy.

## Control Flow
Split flow starts at `xfs_da3_split`, walks from the leaf path back toward the root, and delegates leaf splitting to attr or dir leaf helpers. Internal nodes are split by `xfs_da3_node_split`, which may allocate a new node, rebalance entries, link sibling pointers, and add the child entry from the lower level. If a new child still bubbles past the root, `xfs_da3_root_split` copies the old root to a new block and installs a fresh root containing two child pointers.

Join flow starts at `xfs_da3_join`, walking upward from an emptied or undersized leaf. It asks attr or dir leaf code whether the leaf is too small, removes internal entries with `xfs_da3_node_remove`, tries to coalesce undersized internal nodes with `xfs_da3_node_toosmall`, unbalances entries into the retained sibling, unlinks the dropped block, and frees it through `xfs_da_shrink_inode`. If only one root child remains, `xfs_da3_root_join` copies the child over block zero and frees the child block.

Lookup flow in `xfs_da3_node_lookup_int` descends internal nodes by hash, accounting for duplicate hash keys by searching candidate branches. `xfs_da3_path_shift` moves a populated path to the adjacent leaf at the same tree depth, reading and verifying each newly traversed node or leaf as it rolls down.

Buffer flow maps logical da block numbers through `xfs_dabuf_map`; invalid holes normally mark the directory or attribute fork sick and return corruption, while callers may opt into hole tolerance for probe-style reads.

## Dependencies
- Includes XFS mount, inode, transaction, bmap, dir2, attr leaf, buffer item, log, trace, error tag, and health interfaces.
- Calls attr leaf routines such as `xfs_attr3_leaf_split`, `xfs_attr3_leaf_toosmall`, `xfs_attr3_leaf_unbalance`, `xfs_attr_leaf_lasthash`, and attr header checks.
- Calls directory leaf routines such as `xfs_dir2_leafn_split`, `xfs_dir2_leafn_toosmall`, `xfs_dir2_leafn_unbalance`, `xfs_dir2_leaf_lasthash`, and dir leaf header checks.
- Relies on bmap APIs including `xfs_bmap_first_unused`, `xfs_bmapi_write`, `xfs_bmapi_read`, `xfs_bunmapi`, and `xfs_bmap_last_before`.
- Uses metadata verification helpers, CRC helpers, transaction buffer logging, shutdown/corruption reporting, and tracing.

## Integration Points
- Shared by both directory and xattr code through `xfs_da_args`, with `whichfork` selecting data fork or attribute fork behavior.
- Directory node and leaf implementations use this file for btree root/node splits, joins, sibling shifts, hash maintenance, block allocation, and buffer reads.
- Attribute leaf/node code uses the same btree plumbing and also exposes `xfs_attr3_node_entry_remove` for removing an indexed attr node entry.
- The mount-time geometry prepared in `xfs_dir2.c` drives node capacity, block sizes, logical section offsets, and allocation counts used throughout this file.
- Verifier and health hooks integrate with XFS metadata IO, marking dir/attr forks sick when invalid block mappings or corrupt headers are observed.

## Risks
- Hash duplicates require careful traversal; stopping at the first matching hash can miss valid names in adjacent entries or branches.
- Split and join code rewrites sibling links, parent pointers, and last-hash keys; missed logging or incorrect path indexes can corrupt the btree.
- v2 and v3 headers share leading link fields but differ in verification metadata; using the wrong header size or magic path can corrupt CRC-enabled filesystems.
- `xfs_da3_swap_lastblock` is a high-risk ENOSPC recovery path because it moves the final btree block, patches siblings, finds the parent, and updates parent pointers before freeing.
- Buffer mapping treats unexpected holes as corruption unless explicitly allowed, so callers must use `XFS_DABUF_MAP_HOLE_OK` only for paths prepared for absent blocks.

## Test/Build Signals
- Kernel build coverage should compile this file with directory, attribute, bmap, and metadata verifier declarations in sync.
- XFS directory and xattr fstests that create/remove enough entries to force leaf/node split, root split, join, and shrink paths are the main behavioral signal.
- Metadata verifier tests should cover bad magic, owner, CRC, block number, LSN, and invalid bmap-hole cases.
- ENOSPC and no-space-reservation directory removal tests are important for `xfs_da_shrink_inode` and `xfs_da3_swap_lastblock`.
