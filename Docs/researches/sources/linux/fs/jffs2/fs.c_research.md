# Research: sources/linux/fs/jffs2/fs.c

## Purpose
Provides Linux VFS-facing JFFS2 inode, setattr, statfs, mount fill, remount, flash setup, and GC inode fetch/release logic.

## Important APIs/data structures
- `jffs2_do_setattr()` writes metadata nodes for chmod/chown/timestamp/truncate changes.
- `jffs2_setattr()`, `jffs2_statfs()`, `jffs2_evict_inode()`, and `jffs2_dirty_inode()` are VFS integration points.
- `jffs2_iget()` reads or instantiates inodes and assigns operation tables by file type.
- `jffs2_new_inode()` allocates a VFS inode and JFFS2 inode cache for namespace creation.
- `jffs2_do_fill_super()` initializes flash geometry, caches, xattrs, mount scan state, root dentry, and GC thread.

## Control flow
Setattr prepares any special metadata payload, reserves flash space, writes a new raw inode node, updates in-core inode fields, updates the fragtree for truncate/extend, obsoletes old metadata, and completes the reservation. Iget allocates or returns a cached inode, reads JFFS2 inode state, sets mode/ids/times/size, loads device metadata if needed, and assigns file/dir/symlink/special operations. Fill-super validates MTD type and geometry, configures flash-specific write-buffer behavior, allocates inode cache hash tables, mounts by scanning/building state, obtains inode 1, creates the root dentry, and starts GC on writable mounts.

## Dependencies
- Uses Linux VFS, fs_context, MTD, pagecache, slab/vmalloc, credentials, CRC, and ACL APIs.
- Depends on nodelist, readinode, write, xattr, ACL, write-buffer, scan/build, and flash setup helpers.
- Operation tables are defined in `dir.c`, `file.c`, and symlink code.

## Integration points
- Superblock setup in `super.c` calls `jffs2_do_fill_super()`.
- Directory creation calls `jffs2_new_inode()`.
- GC calls `jffs2_gc_fetch_inode()` and `jffs2_gc_release_inode()` to safely access live inode state.
- Remount coordinates with GC and write-buffer flushing when transitioning read-only/read-write state.

## Risks
- Setattr/truncate manipulates both metadata nodes and fragtree state; failures mid-way can leave old metadata live and must complete reservations correctly.
- Fill-super has many staged allocations; cleanup labels must stay in reverse dependency order.
- GC inode fetch distinguishes unlinked inodes via `ilookup()` to avoid resurrecting deleted inodes; incorrect state handling can race with final iput.
- Flash type restrictions and write-buffer configuration must match compiled Kconfig support.

## Test/build signals
- Mount tests across NOR, NAND/write-buffer, DataFlash, NOR write-buffer, and UBI configurations exercise setup branches.
- Statfs free-space values should track eraseblock accounting.
- VFS setattr/truncate/chmod/chown and inode eviction tests are important runtime signals.
