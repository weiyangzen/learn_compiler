# Research: sources/linux/fs/jffs2/wbuf.c

## Purpose
`wbuf.c` implements write buffering for NAND, DataFlash, UBI, and NOR devices that cannot safely accept arbitrary byte writes. It also overlays pending write-buffer data onto reads, manages OOB cleanmarkers, handles write failures with recovery/refiling, and schedules delayed write-buffer flushing.

## Important APIs And Data Structures
- Write-buffer flushing: `jffs2_flush_wbuf_gc()`, `jffs2_flush_wbuf_pad()`, and internal `__jffs2_flush_wbuf()`.
- Flash I/O abstraction: `jffs2_flash_writev()`, `jffs2_flash_write()`, and `jffs2_flash_read()`.
- NAND OOB helpers: `jffs2_check_oob_empty()`, `jffs2_check_nand_cleanmarker()`, `jffs2_write_nand_cleanmarker()`, and `jffs2_write_nand_badblock()`.
- Setup/cleanup: `jffs2_nand_flash_setup/cleanup()`, `jffs2_dataflash_setup/cleanup()`, `jffs2_nor_wbuf_flash_setup/cleanup()`, and `jffs2_ubivol_setup/cleanup()`.
- Internal structures include `struct jffs2_inodirty` and write-buffer fields in `struct jffs2_sb_info`.

## Control Flow
Writes enter `jffs2_flash_writev()`. If the medium is not write-buffered, the function delegates to direct writev. Otherwise it serializes writes under `wbuf_sem`, initializes `wbuf_ofs`, enforces contiguous writes, flushes when crossing eraseblocks or filling a write page, writes page-sized chunks directly, buffers remainders, updates summary collection, and records affected inode numbers for later GC flushing.

`__jffs2_flush_wbuf()` requires `alloc_sem`, optionally pads the buffer with dirty bits or a padding node, writes a full write-buffer page with `mtd_write()`, verifies if configured, and on failure invokes `jffs2_wbuf_recover()`. Successful flushes add padding refs when needed, refile blocks waiting on write-buffer completion, clear dirty inode tracking, and advance `wbuf_ofs`.

`jffs2_wbuf_recover()` files the failing block as bad-used or erase-pending, identifies non-obsolete nodes that must be recovered, reconstructs affected bytes from flash and/or the write buffer, reserves GC space in a new block, rewrites recoverable full pages, moves raw-node refs and in-core pointers, and marks old refs obsolete.

Reads call `mtd_read()`, convert full-length ECC warning/error returns to success for upper CRC validation, then overlay any overlapping dirty write-buffer bytes before returning.

Setup functions size the write buffer and cleanmarker policy according to medium type. NAND also allocates OOB scan buffers and supports cleanmarker/badblock operations.

## Dependencies
- Uses MTD read/write/write_oob/read_oob/block_isbad/block_markbad APIs and raw NAND constants.
- Uses `jffs2_add_physical_node_ref()`, `jffs2_link_node_ref()`, reservation helpers, GC helpers, summary helpers, inode fetch/release helpers, and xattr raw-ref handling.
- Uses Linux delayed work, writeback interval, rwsem, mutex, spinlock, and jiffies.

## Integration Points
- Selected by macros/prototypes in `os-linux.h` when `CONFIG_JFFS2_FS_WRITEBUFFER` is enabled.
- `write.c`, `summary.c`, `nodemgmt.c`, `read.c`, `readinode.c`, and `scan.c` call the flash abstraction supplied here.
- `super.c` cancels delayed work and flushes the buffer during sync/unmount.
- `scan.c` uses NAND OOB helpers for cleanmarker and empty-OOB detection.

## Risks
- Non-contiguous writes trigger a fatal `BUG()`, so callers must reserve and write strictly in physical order.
- Recovery is best-effort; repeated write failures or inability to reread old data can lead to logged data loss.
- Ref movement during recovery must update inode, dirent, metadata, and xattr in-core pointers exactly.
- Delayed flush tracking falls back to “all inodes dirty” on allocation failure, which is safe but may increase GC flushing.
- ECC errors are returned as success after a full read, relying on upper CRC validation to reject bad nodes.

## Test And Build Signals
- Build coverage should include `CONFIG_JFFS2_FS_WRITEBUFFER` and `CONFIG_JFFS2_FS_WBUF_VERIFY`.
- Tests should exercise buffered partial writes, page-aligned direct chunks, crossing eraseblock boundaries, fsync/unmount flushes, GC-triggered flush by inode, OOB cleanmarker reads/writes, badblock marking, and simulated write failures.
- Runtime signals include non-contiguous write `BUG()` messages, write verify dumps, recovery success/failure notices, OOB read/write errors, and accounting paranoia checks.
