# Research: sources/linux/fs/fat/dir.c

## Purpose
`dir.c` provides FAT directory traversal, name parsing, readdir, directory ioctls, and directory entry allocation/removal. It is shared by both MS-DOS short-name mode and VFAT long-name mode.

## Important APIs/Data Structures
- `fat_get_entry()` iterates `struct msdos_dir_entry` records across directory blocks.
- `fat_parse_long()` parses VFAT long-name slot chains into UTF-16.
- `fat_parse_short()` renders 8.3 names according to mount options and NLS tables.
- `fat_search_long()`, `fat_scan()`, and `fat_scan_logstart()` locate directory entries.
- `fat_dir_operations` implements VFS directory file operations.
- `fat_add_entries()`, `fat_remove_entries()`, and `fat_alloc_new_dir()` mutate directories.
- `struct fat_slot_info` reports entry position, buffer, and slot count to callers.

## Control Flow
Directory iteration maps offsets through `fat_bmap()`, reads blocks with `sb_bread()`, and advances entry-by-entry. VFAT scanning first parses long-name slots when present, validates checksums against the following 8.3 alias, then compares both short and long display names. Readdir emits synthetic root `.`/`..` entries, skips deleted/volume entries, converts names, and emits d_type from `ATTR_DIR`.

Entry removal deletes the short-name slot first so the file disappears even if later long-name cleanup fails. Entry creation first searches for reusable free slots, writes long slots before the final short slot, and allocates new clusters if the directory must grow.

## Dependencies
The file depends on `fat.h`, NLS conversion helpers, buffer heads, metadata buffer tracking, user-copy helpers for ioctl readdir, and FAT block mapping/allocation functions from `cache.c`, `fatent.c`, and `misc.c`.

## Integration Points
`namei_msdos.c` and `namei_vfat.c` call scanning, add, remove, empty-directory, and new-directory helpers. `inode.c` uses `fat_subdirs()` during inode construction. `nfs.c` uses `fat_get_dotdot_entry()` and `fat_scan_logstart()` to reconnect exported directories.

## Risks
Long-name slot parsing is sensitive to malformed sequence ids, checksums, and EOF in the middle of slot chains. Directory mutation ordering is intentional: writing the short slot last and deleting it first prevents half-visible entries. Allocation can span two clusters for maximum slot payloads on 512-byte clusters. Readdir ioctl compatibility paths copy to user memory and can fail after partial state updates.

## Test/Build Signals
No direct KUnit tests target `dir.c`. Runtime coverage comes from lookup, readdir, create, unlink, mkdir, rmdir, rename, and legacy VFAT ioctl behavior. Build signals include successful linkage of `fat_dir_operations` and exported helpers used by both MS-DOS and VFAT namei modules.
