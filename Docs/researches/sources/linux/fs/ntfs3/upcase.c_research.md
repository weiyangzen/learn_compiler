# Research: sources/linux/fs/ntfs3/upcase.c

## Purpose
`upcase.c` implements NTFS name comparison and hashing using the volume `$UpCase` table. It supports case-sensitive and case-insensitive comparisons in the forms needed by directory lookup, attribute ordering, and dentry hashing.

## Important APIs/Data Structures
- `upcase_unicode_char()` maps ASCII lowercase quickly and otherwise indexes the loaded upcase table.
- `ntfs_cmp_names()` compares two little-endian UTF-16 names.
- `ntfs_cmp_names_cpu()` compares a CPU-endian `struct cpu_str` with a little-endian `struct le_str`.
- `ntfs_names_hash()` folds upcased UTF-16 code units into a VFS name hash.

## Control Flow
The comparison helpers first try direct comparison when case-sensitive ordering may matter. If a difference appears and `bothcase` plus an upcase table require NTFS ordering, they jump into a case-insensitive pass from the current position. When only case-insensitive comparison is requested, they go directly to upcase comparison. Length differences break ties, and `bothcase` preserves the original case-sensitive difference when names are otherwise equal case-insensitively.

## Dependencies
The file includes kernel type helpers and `ntfs_fs.h`. It depends on `sbi->upcase` being loaded during mount and uses endian conversion for on-disk UTF-16 strings.

## Integration Points
- `record.c` uses `ntfs_cmp_names()` to keep attributes sorted by type and name.
- Directory lookup and dentry operations use the comparison and hash helpers for case-sensitive or case-insensitive NTFS name semantics.
- The mount path in `super.c` loads and optionally shares the `$UpCase` table consumed here.

## Risks
- The helpers assume `upcase` is valid for non-ASCII characters; calling them before `$UpCase` is loaded would be unsafe.
- Name ordering differences can affect directory lookup, duplicate detection, and attribute insertion.
- The `bothcase` behavior is subtle because it combines case-insensitive equality with case-sensitive tie-breaking.
- UTF-16 values are compared as code units, not normalized Unicode strings.

## Test/Build Signals
- Tests should cover ASCII, non-ASCII upcase-table entries, equal names with different case, prefix names, and length tie-breaks.
- Case-insensitive mount mode should exercise dentry hashing and lookup.
- Attribute insertion tests should verify stable ordering for names differing only by case.
