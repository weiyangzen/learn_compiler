# Research: sources/linux/fs/jffs2/os-linux.h

## Purpose
`os-linux.h` is the Linux integration header for JFFS2. It maps generic JFFS2 objects to Linux VFS objects, defines OS-specific helpers, selects write-buffer or direct-MTD behavior based on configuration, and declares Linux-facing JFFS2 entry points.

## Important APIs And Data Structures
- Object mapping macros include `JFFS2_INODE_INFO()`, `OFNI_EDONI_2SFFJ()`, `JFFS2_SB_INFO()`, and `OFNI_BS_2SFFJ()`.
- VFS metadata macros expose size, mode, uid, gid, rdev, and clamped timestamps through `JFFS2_F_I_*`.
- `jffs2_init_inode_info()` initializes per-inode JFFS2 state: version, fragtree, metadata, dirents, symlink target, flags, and compressor selection.
- Flash I/O macros either map directly to `mtd_read()` / `jffs2_flash_direct_write*()` or declare write-buffered functions from `wbuf.c`.
- The header declares inode, file, dir, symlink, mount, GC, xattr-adjacent, flash, and writev APIs consumed across the JFFS2 implementation.

## Control Flow
The header has two main compile-time branches. Without `CONFIG_JFFS2_FS_WRITEBUFFER`, writes go directly through `writev.c`, reads call `mtd_read()`, write-buffer flush/setup helpers collapse to no-ops, and capability helpers report no NAND/DataFlash/UBI write-buffer state.

With `CONFIG_JFFS2_FS_WRITEBUFFER`, the same API names become real functions implemented in `wbuf.c`, `jffs2_is_writebuffered(c)` depends on `c->wbuf`, and flash type helpers distinguish NAND, DataFlash, UBI volumes, and NOR devices that need write buffering.

`jffs2_can_mark_obsolete()` is also conditional. Summary builds disable physical obsolete marking; otherwise direct NOR usually can clear bits, while write-buffered builds consult `MTD_BIT_WRITEABLE`.

## Dependencies
- Depends on Linux VFS types such as `struct inode`, `struct super_block`, `struct file_operations`, `struct inode_operations`, `struct address_space_operations`, `struct fs_context`, and `struct kstatfs`.
- Depends on MTD flags and types such as `MTD_BIT_WRITEABLE`, `MTD_NANDFLASH`, `MTD_DATAFLASH`, `MTD_UBIVOLUME`, and `MTD_NORFLASH`.
- Uses `struct kvec` for vectorized flash writes.

## Integration Points
- Used by all listed C files through `nodelist.h` inclusion paths and direct JFFS2 object access.
- Connects `super.c` to VFS operation tables and mount lifecycle helpers.
- Connects `write.c`, `read.c`, `readinode.c`, `scan.c`, and `summary.c` to a stable flash I/O abstraction independent of write-buffer configuration.
- Declares `jffs2_symlink_inode_operations`, which is defined by `symlink.c`.

## Risks
- Many behaviors are preprocessor-selected; a change that works in direct-write builds may fail in write-buffered or summary builds.
- `sleep_on_spinunlock()` intentionally unlocks a spinlock around sleep; misuse would create missed wakeups or lock ordering problems.
- Timestamp conversion clamps to 32-bit JFFS2 on-flash fields, so future or negative Linux times lose information.
- Macro wrappers hide whether a helper is a function, direct MTD call, or no-op, which can obscure error propagation.

## Test And Build Signals
- Build matrix should cover direct NOR, write-buffered NAND/DataFlash/UBI/NOR, summary enabled/disabled, and xattr/ACL options.
- Compile signals include missing declarations for VFS operation tables and mismatched signatures after kernel API changes.
- Runtime tests should verify direct and write-buffered `jffs2_flash_read/write/writev` consistency and read-only behavior through `jffs2_is_readonly()`.
