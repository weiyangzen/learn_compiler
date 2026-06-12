# Research: sources/linux/fs/hpfs/dentry.c

## Purpose
This file implements HPFS dcache hashing and comparison so Linux dentries follow HPFS case-insensitive name semantics and trailing dot/space handling.

## Important APIs and Data Structures
`hpfs_hash_dentry()` computes a case-folded hash using the mounted code-page table. `hpfs_compare_dentry()` validates and compares a candidate name against an existing dentry name. `hpfs_dentry_operations` publishes these functions through `.d_hash` and `.d_compare`.

## Control Flow
Hashing adjusts the effective length for ordinary names by trimming trailing dots and spaces, then hashes each uppercased byte. Comparison adjusts the existing name length, validates the incoming name with `hpfs_chk_name()`, and calls `hpfs_compare_names()` for code-page-aware case-insensitive comparison.

## Dependencies
The file depends on name helpers in `name.c`, the code-page table in `hpfs_sb_info`, and Linux dcache hashing APIs.

## Integration Points
Superblock setup assigns these dentry operations so lookup and cache matching agree with HPFS directory-tree ordering. Directory lookup in `dir.c` uses the same name validation/comparison helpers, keeping disk and dcache semantics aligned.

## Risks
Hashing and comparison must match exactly; otherwise dentries can alias incorrectly or fail lookup. Special handling for `.` and `..` avoids trimming those names like ordinary HPFS names. Invalid incoming names compare unequal rather than being accepted by dcache.

## Test and Build Signals
Runtime signals include case-insensitive lookup hits, trailing dot/space equivalence, rejection of invalid names, and consistent behavior between cached and uncached path lookup.
