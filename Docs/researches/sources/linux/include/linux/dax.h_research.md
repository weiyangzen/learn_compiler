# Research: sources/linux/include/linux/dax.h

## Purpose
`dax.h` declares the Direct Access API used by filesystems, block devices, and device-DAX providers to bypass the page cache and map persistent or special memory directly. It covers DAX device operations, filesystem-DAX coordination, layout invalidation, poisoned-media recovery, and hmem resource walking.

## Important APIs/data structures
`dax_entry_t` is the radix/xarray entry token type used for locked mapping entries. `enum dax_access_mode` distinguishes ordinary direct access from recovery writes. `struct dax_operations` provides `direct_access`, `zero_page_range`, and optional `recovery_write`. `struct dax_holder_operations` lets a holder receive failure notifications.

Key APIs include `alloc_dax()`, `put_dax()`, `kill_dax()`, `dax_dev_get()`, `dax_direct_access()`, `dax_zero_page_range()`, `dax_recovery_write()`, `dax_add_host()`, `fs_dax_get_by_bdev()`, `fs_dax_get()`, `dax_writeback_mapping_range()`, mapping-entry lock/unlock helpers, `dax_iomap_rw()`, `dax_iomap_fault()`, `dax_break_layout()`, dedupe/remap preparation helpers, and `walk_hmem_resources()`.

## Control flow
DAX providers allocate a `dax_device` with operations, attach it to a disk or holder, and expose direct address translation. Filesystems acquire references, use iomap-based read/write and fault helpers, lock mapping entries around layout-sensitive operations, write back or invalidate DAX ranges, and break layouts before operations that conflict with direct mappings.

## Dependencies
The header depends on fs, mm, radix-tree, iomap-facing types, block devices, address spaces, folios, and resource/device types. Large portions are feature-gated by `CONFIG_DAX`, `CONFIG_FS_DAX`, `CONFIG_BLOCK`, and `CONFIG_DEV_DAX_HMEM_DEVICES`, with inline stubs returning no-op, NULL, `-EOPNOTSUPP`, or related errors when disabled.

## Integration points
It is an integration layer between persistent memory/device memory providers, filesystems using iomap, block disks, memory-failure handling, writeback control, and VM fault handling. `daxdev_mapping_supported()` ties synchronous mappings to inode DAX state and device synchronicity.

## Risks
Callers must honor configuration stubs and not assume DAX availability. Layout-breaking and mapping-entry locking are correctness-sensitive; missing them risks races with page faults or direct mappings. `dax_mem2blk_err()` highlights that hwpoison errors need translation when DAX behaves as block storage. Provider operations must accurately report accessible page counts and PFNs.

## Test/build signals
Build signals include combinations with DAX disabled, FS_DAX-only callers, and full block plus FS_DAX support. Runtime signals include iomap DAX reads/writes, page faults, layout invalidation, writeback, zeroing, recovery writes, holder failure notification, and hmem resource enumeration behaving correctly.
