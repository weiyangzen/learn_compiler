# Research: sources/linux/fs/jffs2/nodemgmt.c

## Purpose
`nodemgmt.c` manages physical node allocation, eraseblock selection, reservation completion, node obsolescence, and garbage-collection wakeup decisions for JFFS2. It is the central accounting layer between higher-level inode/dirent writers and low-level eraseblock lists.

## Important APIs And Data Structures
- `jffs2_reserve_space()` reserves writable flash space for normal or deletion writes, holds `c->alloc_sem` on success, and may drive garbage collection before returning space.
- `jffs2_reserve_space_gc()` is the garbage-collection reservation path; it loops on `-EAGAIN` without taking `alloc_sem`.
- `jffs2_add_physical_node_ref()` records a newly written node in the target eraseblock and validates that writes are appended to `c->nextblock`.
- `jffs2_complete_reservation()` releases the allocation semaphore and triggers garbage collection.
- `jffs2_mark_node_obsolete()` updates raw-node flags, eraseblock accounting, block list membership, and, when possible, clears `JFFS2_NODE_ACCURATE` on flash.
- `jffs2_thread_should_wake()` decides whether the background GC thread should run.
- Core structures are `struct jffs2_sb_info`, `struct jffs2_eraseblock`, `struct jffs2_raw_node_ref`, and `struct jffs2_inode_cache`.

## Control Flow
Space reservation starts in `jffs2_reserve_space()`, which pads the requested size, locks `alloc_sem`, checks the reserved pool with `jffs2_rp_can_write()`, and repeatedly ensures enough free or erasing blocks exist. If free blocks are low, it calculates dirty and possible available space, invokes `jffs2_garbage_collect_pass()`, waits for erase completion if necessary, and retries.

Actual placement is delegated to `jffs2_do_reserve_space()`. It writes summaries when required, closes a full or unsuitable `nextblock`, asks `jffs2_find_nextblock()` for a fresh free eraseblock, handles cleanmarker obsolescence, and returns the usable length. `jffs2_find_nextblock()` pulls from `free_list`, or triggers erases from `erasable_list` / `erasable_pending_wbuf_list` when no free block is available.

After a caller writes to flash, `jffs2_add_physical_node_ref()` links the node reference, updates block accounting, and moves a completely clean full block to `clean_list`. `jffs2_complete_reservation()` then wakes GC and releases the reservation.

Obsolescence flows through `jffs2_mark_node_obsolete()`: it computes the node length, moves bytes from used/unchecked to dirty or wasted, refiles blocks across clean/dirty/very-dirty/erase-pending lists, and optionally rewrites the node header on flash to clear the accurate bit. It also removes obsolete refs from inode or xattr ref lists when safe.

## Dependencies
- Includes `nodelist.h` and `debug.h` for JFFS2 core structures, ref helpers, accounting checks, and GC helpers.
- Uses Linux synchronization and task APIs: mutexes, spinlocks, wait queues, `cond_resched()`, and `signal_pending()`.
- Uses MTD access through `jffs2_flash_read()` and `jffs2_flash_write()`.
- Summary decisions call `jffs2_sum_*()` helpers, and write-buffer branches call `jffs2_flush_wbuf_pad()` / `jffs2_wbuf_dirty()`.

## Integration Points
- Called by write paths in `write.c` before and after raw inode/dirent writes.
- Called by `wbuf.c` recovery and padding paths when node refs must be added or blocks refiled.
- Supplies GC wake criteria to the background GC code declared in `os-linux.h`.
- Coordinates with scan/readinode state by respecting `JFFS2_SB_FLAG_SCANNING` and `JFFS2_SB_FLAG_BUILDING`.

## Risks
- Accounting is highly coupled: incorrect transitions among `used_size`, `dirty_size`, `wasted_size`, `unchecked_size`, and global counters can corrupt GC decisions.
- `jffs2_add_physical_node_ref()` assumes append-only placement relative to `nextblock`; non-contiguous writes become `-EINVAL`.
- Obsolete-on-flash marking is conditional on MTD capabilities, read-only state, and build/scan flags; behavior differs across NOR, NAND, summary, and write-buffer configurations.
- Several paths intentionally drop and reacquire `erase_completion_lock`; lock ordering with `alloc_sem` and `erase_free_sem` is critical.
- `jffs2_mark_node_obsolete()` has special xattr and NAND caveats where refs may stay linked longer than normal.

## Test And Build Signals
- Build coverage should include `CONFIG_JFFS2_FS_WRITEBUFFER`, `CONFIG_JFFS2_SUMMARY`, and `CONFIG_JFFS2_FS_XATTR` combinations because they alter reservation and obsolete-node behavior.
- Runtime signals are warning paths for wrong write location, off-device node refs, accounting sanity/paranoia checks, and write/read failures during obsolete marking.
- Functional tests should exercise full-media `-ENOSPC`, deletion under reserved space, GC-triggered reservations, cleanmarker-only blocks, and node obsolescence on both bit-writeable and non-bit-writeable media.
