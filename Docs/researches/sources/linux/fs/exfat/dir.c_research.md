# Research: sources/linux/fs/exfat/dir.c

## Purpose

`dir.c` implements exFAT directory iteration, dentry classification and construction, dentry-set caching, directory entry lookup helpers, empty-entry validation, and volume-label read/write. It is the low-level directory-entry engine used by VFS name operations.

## Important APIs/data structures

- Public APIs include `exfat_alloc_new_dir()`, `exfat_calc_num_entries()`, `exfat_get_entry_type()`, `exfat_init_dir_entry()`, `exfat_init_ext_entry()`, `exfat_remove_entries()`, `exfat_update_dir_chksum()`, `exfat_put_dentry_set()`, `exfat_get_dentry()`, `exfat_get_dentry_cached()`, `exfat_get_dentry_set()`, `exfat_get_empty_dentry_set()`, `exfat_find_dir_entry()`, `exfat_count_dir_entries()`, `exfat_read_volume_label()`, and `exfat_write_volume_label()`.
- `struct exfat_entry_set_cache` holds buffer heads for a multi-entry file record.
- `struct exfat_chain` describes directory cluster chains.
- `struct exfat_dir_entry`, `struct exfat_uni_name`, and raw `struct exfat_dentry` connect on-disk dentries to in-memory lookup results.
- `exfat_dir_operations` provides `.iterate_shared`, ioctl, fsync, and lease operations for directories.

## Control flow

Directory iteration uses `exfat_iterate()`, which emits dot entries, allocates a temporary name buffer, locks `s_lock`, calls `exfat_readdir()` to scan file/directory entries, unlocks before `dir_emit()`, and loops until end-of-directory or error. Dentry creation uses `exfat_init_dir_entry()` for file/stream entries and `exfat_init_ext_entry()` for filename entries, followed by checksum update. Dentry-set reads use `__exfat_get_dentry_set()` to read all sectors spanning a file record, and `exfat_get_dentry_set()` validates expected file/stream/name/secondary ordering. Lookup scanning in `exfat_find_dir_entry()` walks directory chains, compares name hashes and UTF-16 names, updates search and empty-entry hints, and detects loops. Volume-label operations search root directory volume entries or allocate a one-entry empty slot.

## Dependencies

This file depends on buffer heads, block readahead, name allocation helpers, VFS directory iteration wrappers, checksum helpers, NLS conversion, cluster/FAT helpers, allocation/free helpers, and shared exFAT locks and hints.

## Integration points

`namei.c` uses dentry-set and search APIs for create, lookup, unlink, mkdir, rmdir, and rename. `inode.c` uses dentry-set APIs to write inode metadata back to directory entries. `file.c` exposes volume-label ioctls through `exfat_read_volume_label()` and `exfat_write_volume_label()`. `balloc.c` and `nls.c` scan root-directory dentries using `exfat_get_dentry()` and `exfat_get_entry_type()`.

## Risks

Directory records span multiple 32-byte dentries and may cross sectors/clusters; off-by-one errors can corrupt adjacent entries. Compatibility behavior allows deleted entries after unused entries when validating empty slots, but used entries after unused entries are treated as corruption. Checksums must be refreshed whenever a dentry set changes. Directory scans must handle FAT loops and malformed secondary-entry sequences. `WRAP_DIR_ITER(exfat_iterate) // FIXME!` is a visible local build/porting concern.

## Test/build signals

Functional signals include `readdir`, long-name lookup, create/delete/reuse of empty slots, rename with longer names, volume-label get/set, corrupted dentry sequences, and directories near the `MAX_EXFAT_DENTRIES` limit. Build signals include availability of `WRAP_DIR_ITER`, buffer-head APIs, and exFAT helper declarations.
