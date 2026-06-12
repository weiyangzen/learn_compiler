# Research: sources/linux/fs/xfs/libxfs/xfs_trans_inode.c

## Purpose
This file implements small but central transaction helpers for inodes: joining locked inodes to transactions, updating inode timestamps transactionally, marking inode log fields dirty, and rolling a transaction while keeping an inode joined.

## Important APIs/Data Structures
- `xfs_trans_ijoin` initializes or reuses `struct xfs_inode_log_item`, records unlock flags, clears per-transaction dirty flags, and adds the inode item to the transaction.
- `xfs_trans_ichgtime` updates ctime, and optionally mtime, atime, and creation time.
- `xfs_trans_log_inode` marks a transaction dirty, handles `i_version` bumping, and records inode dirty flags.
- `xfs_trans_roll_inode` logs inode core state, rolls the transaction, and rejoins the inode.

## Control Flow
`xfs_trans_ijoin` asserts exclusive locking and stale-state constraints before attaching the log item. `xfs_trans_log_inode` sets transaction dirty state, uses `test_and_set_bit` to detect first logging in a transaction, possibly increments the VFS inode version, then ORs requested log flags into the inode log item. `xfs_trans_roll_inode` performs a core log, calls the transaction roll helper, and rejoins on success.

## Dependencies
The file depends on XFS transaction internals, inode log item support, VFS inode timestamp/version APIs, inode locking assertions, and log flag definitions from XFS format headers.

## Integration Points
Any code modifying inode metadata through a transaction uses these helpers, including RTG metadata inode creation/commit, symlink writes, superblock/metadir operations that log inodes, and btree root flush/commit paths.

## Risks
Callers must hold the inode ILOCK exclusively. Joining an already-associated inode or logging stale inodes violates assertions. Incorrect log flags can omit disk updates or force unnecessary version bumps. Rolling requires the caller to handle errors and maintain locking expectations.

## Test/Build Signals
Signals include assertion failures under debug builds, inode log item state in transaction tests, timestamp/iversion behavior, and higher-level metadata operations that depend on correct inode logging.
