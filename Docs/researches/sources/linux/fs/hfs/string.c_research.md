# Research: sources/linux/fs/hfs/string.c

## Purpose
Implements HFS case-insensitive filename hashing and comparison using classic Macintosh lexical ordering.

## Important APIs/Data Structures
`caseorder[256]` maps bytes to HFS comparison weights. `hfs_hash_dentry()` hashes dentries after case folding and truncation to `HFS_NAMELEN`. `hfs_strcmp()` compares two byte strings in HFS order. `hfs_compare_dentry()` provides dcache equality semantics. The functions are exported for KUnit when visibility support is enabled.

## Control Flow
Hashing iterates up to the HFS maximum name length and feeds folded bytes into the VFS name hash. Comparison walks both strings until a folded-byte difference or length difference. Dentry comparison checks HFS length truncation rules first, then byte-wise folded equality.

## Dependencies
Uses dcache hashing helpers and HFS name-length constants from `hfs_fs.h`. KUnit visibility macros allow `string_test.c` to call the functions.

## Integration Points
`hfs_dentry_operations` in `sysdep.c` wires these functions into VFS dentry lookup. Catalog key comparison also uses `hfs_strcmp()`.

## Risks
The ordering is byte-table based and assumes names are already in the on-disk Macintosh encoding. Any mismatch with `trans.c` NLS conversion can produce surprising lookup/collation behavior.

## Test/Build Signals
`string_test.c` provides KUnit tests for equality, case folding, hashing, differing lengths, and HFS name-length boundary behavior.
