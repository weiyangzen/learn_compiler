# Research: sources/linux/fs/hpfs/name.c

## Purpose
This file implements HPFS filename validation, case conversion, comparison, DOS 8.3 long-name detection, and OS/2-style trailing character adjustment.

## Important APIs and Data Structures
Public helpers include `hpfs_upcase()`, `hpfs_chk_name()`, `hpfs_translate_name()`, `hpfs_compare_names()`, `hpfs_is_name_long()`, and `hpfs_adjust_length()`. The code uses the mounted code-page table from `hpfs_sb_info` for bytes 128-255.

## Control Flow
Validation trims trailing dots/spaces, rejects empty names, `.`/`..`, too-long names, and characters forbidden by HPFS. Translation optionally lowercases names for presentation when the lowercase mount behavior is active. Comparison uppercases both names byte-by-byte and treats HPFS last sentinel entries as greater than all ordinary names. Long-name detection checks DOS-compatible base and extension constraints.

## Dependencies
The file depends on code-page tables loaded by `map.c`, HPFS superblock state, and helper declarations in `hpfs_fn.h`.

## Integration Points
Dentry hashing/comparison, directory lookup, dnode insertion, readdir translation, and namei create/rename validation all use these helpers. Consistency here is required for both on-disk tree ordering and VFS dcache behavior.

## Risks
`hpfs_is_name_long()` contains subtle DOS-name rules; mistakes affect the dirent `not_8x3` flag. Case folding must match the loaded HPFS code page or lookup can miss names. Trailing dot/space trimming changes the effective name length before disk operations.

## Test and Build Signals
Runtime signals include case-insensitive lookup, lowercase presentation mode, rejection of invalid characters, trailing dot/space equivalence, long-name flag consistency warnings in strict mode, and correct ordering in directories containing mixed-case or extended-character names.
