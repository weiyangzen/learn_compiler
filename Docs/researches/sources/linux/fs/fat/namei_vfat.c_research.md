# Research: sources/linux/fs/fat/namei_vfat.c

## Purpose
`namei_vfat.c` implements the VFAT long-filename front end, including case-sensitive or case-insensitive dentry operations, Unicode name conversion, short-alias generation, long-name slot construction, file operations, rename exchange, and filesystem registration for `"vfat"`.

## Important APIs/Data Structures
- `vfat_dentry_ops` and `vfat_ci_dentry_ops` provide compare/hash/revalidate behavior.
- `struct shortname_info` tracks whether generated 8.3 base/ext components are valid, upper, or lower.
- `vfat_create_shortname()` generates unique 8.3 aliases and `lcase` flags.
- `xlate_to_uni()` converts user names to UTF-16, including optional `:XXXX` escapes.
- `vfat_build_slots()` creates long-name slots plus final 8.3 directory entry.
- `vfat_dir_inode_operations` installs VFAT directory VFS operations.

## Control Flow
Lookup strips trailing dots, searches by long or short name through `fat_search_long()`, builds an inode, and may move an existing alias dentry for non-directory locality. Negative dentries store parent i_version so newly created short aliases can invalidate stale negatives.

Create and mkdir build slots, add entries, increment directory i_version, and instantiate inodes. Unlink/rmdir remove all slots and detach inodes. Rename creates or reuses the target slot set, reattaches inode positions, updates `..` for cross-directory directory moves, removes old slots, and has rollback paths. `RENAME_EXCHANGE` swaps two inodes' `i_pos` values and updates both `..` entries and link counts as needed.

## Dependencies
The file depends on `fat.h`, NLS conversion, UTF-8/UTF-16 helpers, dcache/namei APIs, jiffies for randomized alias tails, and shared directory/inode/timestamp functions.

## Integration Points
VFAT is the long-name front end over the shared FAT core. Its `setup()` installs VFAT directory operations and selects case-insensitive dentry operations unless strict name checking is requested. It shares file operations and mount parsing through `fat_fill_super()` and `fat_parse_param()`.

## Risks
Short-alias generation must avoid collisions and preserve Windows compatibility rules. UTF-8, NLS, and `unicode_xlate` paths have different failure modes. Negative dentry revalidation depends on directory i_version increments during create/remove/rename. Rename and exchange have complex rollback paths where partial sync failures can leave corruption requiring `fat_fs_error()`.

## Test/Build Signals
No direct tests target VFAT namei. Runtime signals include long-name creation, 8.3 alias lookup, case-insensitive matching, trailing-dot behavior, Unicode escape handling, rename over files/directories, and `RENAME_EXCHANGE`. Build signal is module registration through `module_init(init_vfat_fs)`.
