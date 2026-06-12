# Research: sources/linux/fs/xfs/xfs_attr_inactive.c

## Purpose
`xfs_attr_inactive.c` removes an inode's entire extended attribute fork during inode inactivation. It invalidates remote value buffers, walks and invalidates leaf/node blocks, truncates the attr fork, and removes the in-core fork.

## Important APIs/Data Structures
- `xfs_attr3_rmt_stale` maps remote attribute value blocks and marks their buffers stale.
- `xfs_attr3_leaf_inactive` scans a leaf for remote values and invalidates each remote value range.
- `xfs_attr3_node_inactive` recursively walks attr btree nodes, processes children, invalidates child buffers, removes parent entries, and rolls transactions.
- `xfs_attr3_root_inactive` starts from attr block zero and dispatches to node or leaf invalidation.
- `xfs_attr_inactive` is the exported fork removal entry point.

## Control Flow
The public function first checks under a shared inode lock for an attr fork. If present, it allocates an attr invalidation transaction, takes the inode lock exclusively, joins the inode, and if extents exist walks the attr tree depth-first. Remote value buffers are staled before extents are removed because they are not logged. The root leaf is reinitialized before truncating extents so crash recovery sees an empty leaf rather than stale entries. Finally, the code invalidates the root block, truncates the fork to zero, removes the attr fork metadata, and commits. On errors, the transaction is canceled and the in-core attr fork is zapped before unlocking.

## Dependencies
The file depends on XFS attr leaf/node formats, remote attribute helpers, bmap read/truncate, transaction rolling, buffer invalidation, quota-free attr inactivation reservations, dirattr health marking, and corruption detection.

## Integration Points
Inode inactivation calls `xfs_attr_inactive` when extended attributes must be destroyed. The code integrates with buffer cache invalidation, attr fork bmap truncation, and health reporting so later scrub can see sick attr forks.

## Risks
The recursive node walk must enforce `XFS_DA_NODE_MAXDEPTH` to avoid stack blowup and corrupt loops. It releases buffers before transaction rolls to avoid holding log-flushed buffers. Remote value buffer staling must happen before the block mappings are removed. The in-core fork is removed even on error, so callers must understand that memory state no longer reflects disk state after failures.

## Test/Build Signals
Tests should remove files with no attr fork, local attr fork, leaf attr fork, node attr fork, and remote-value attrs. Fault injection should cover corruption magic, excessive depth, transaction roll failures, and remote stale failures. Recovery tests should crash during attr fork truncation and confirm no stale remote attr references survive.
