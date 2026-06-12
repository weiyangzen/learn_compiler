# Research: sources/linux/fs/jfs/resize.c

## Purpose
`resize.c` implements online JFS filesystem growth through `jfs_extendfs`. It recalculates filesystem, fsck workspace, and inline log placement; extends the block allocation map; updates inode allocation metadata when allocation group sizing changes; and finalizes primary and secondary superblocks.

## Important APIs and Data Structures
The public entry point is `jfs_extendfs(struct super_block *sb, s64 newLVSize, int newLogSize)`. It works with `struct jfs_sb_info`, the block map inode (`ipbmap`), inode map (`ipimap`), `struct bmap`, `struct jfs_log`, and on-disk `struct jfs_superblock`.

Macros such as `BLKTODMAPN`, `BITSPERPAGE`, and megabyte constants help compute map-file and workspace sizes. The function calls `dbExtendFS`, `dbFinalizeBmap`, `dbSync`, `diExtendFS`, `diSync`, `xtAppend`, `lmLogFormat`, `lmLogShutdown`, and `lmLogInit`.

## Control Flow
The function first checks whether the logical volume has actually grown, verifies requested size against the block device, rejects read-only filesystems, and computes new inline-log and fsck workspace placement. It refuses any configuration that would shrink the filesystem.

If an inline log can be safely formatted before quiescing, it does so. Then `txQuiesce` blocks new transactions. For inline-log filesystems, it marks `FM_EXTENDFS` in the superblock, writes transitional descriptors, formats and reinitializes the new log. The block map is extended in a loop: existing map capacity is consumed with `dbExtendFS`, and if more map pages are needed, the bmap file is synchronously flushed and grown with `xtAppend` in a forced transaction.

After the map covers the new space, `dbFinalizeBmap` completes bmap state. If allocation group size changed, `diExtendFS` and `diSync` update the inode allocation map. Finalization syncs the bmap, copies the primary bmap inode to the secondary, updates superblock size, AG size, log, fsck descriptors, and log serial, writes secondary then primary superblocks, and resumes transactions.

## Dependencies
The file depends on JFS metapages, dinodes, inode map, block map, transaction manager, log manager, and superblock helpers. Linux dependencies include buffer heads, quota operations, block-device sizing, and VFS inode/writeback helpers.

## Integration Points
`super.c` invokes `jfs_extendfs` during remount/reconfigure when the `resize` option is parsed. `jfs_xtree.c` provides `xtAppend` for growing the bmap file. The log and map updates must align with JFS recovery behavior because `FM_EXTENDFS` tells logredo/fsck how to interpret an interrupted resize.

## Risks
The code coordinates several persistent regions; failures between transitional and final superblock writes rely on recovery tools honoring `FM_EXTENDFS`. Inline-log movement is especially sensitive because the old log is shut down and the new one formatted while transactions are quiesced. The block map growth loop must avoid allocating beyond newly mapped capacity, and resize must never shrink `db_mapsize`.

## Test/Build Signals
Build coverage requires JFS resize hooks and xtree append support. Runtime signals include remount with `resize`, growth with and without inline logs, huge growth requiring multiple bmap-file extensions, allocation group size changes, clean recovery after interrupted resize markers, and rejection of invalid, unchanged, shrinking, or read-only resize attempts.
