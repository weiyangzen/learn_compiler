# Research: sources/linux/fs/hfs/string_test.c

## Purpose
Provides KUnit coverage for HFS string comparison, dentry hashing, and dentry comparison semantics.

## Important APIs/Data Structures
Defines test cases `hfs_strcmp_test`, `hfs_hash_dentry_test`, and `hfs_compare_dentry_test`, collected in `hfs_string_test_cases` and `hfs_string_test_suite`. Uses `struct qstr`, an empty `struct dentry`, and exported KUnit-visible functions from `string.c`.

## Control Flow
The suite runs comparison checks for equal, unequal, case-insensitive, length-different, special-character, and boundary strings. Hash tests verify case variants produce the same hash and distinct names differ. Dentry comparison tests exact, case-insensitive, length mismatch, empty string, and `HFS_NAMELEN` truncation behavior.

## Dependencies
Depends on `CONFIG_KUNIT`, KUnit test macros, HFS string APIs exported through `EXPORT_SYMBOL_IF_KUNIT`, and `MODULE_IMPORT_NS("EXPORTED_FOR_KUNIT_TESTING")`.

## Integration Points
Built as part of HFS KUnit test configuration when enabled. It validates the dentry operations used by `sysdep.c` and catalog key ordering assumptions.

## Risks
The tests use ASCII-like strings and do not deeply exercise non-ASCII MacRoman ordering, NLS translation, or collision-heavy hashing. They validate expected behavior but not full ARDI table compatibility.

## Test/Build Signals
Successful KUnit run reports suite `hfs_string` with all three cases passing. Build signal requires the HFS string functions to remain KUnit-visible.
