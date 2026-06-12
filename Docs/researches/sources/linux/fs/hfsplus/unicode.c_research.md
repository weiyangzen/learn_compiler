# Research: sources/linux/fs/hfsplus/unicode.c

## Purpose
Implements HFS+ Unicode filename comparison, case folding, normalization, charset conversion, POSIX/HFS+ character compatibility mapping, and dentry hash/compare operations.

## Important APIs/Data Structures
Exports KUnit-visible/public functions `hfsplus_strcasecmp()`, `hfsplus_strcmp()`, `hfsplus_uni2asc_str()`, `hfsplus_uni2asc_xattr_str()`, `hfsplus_asc2uni()`, `hfsplus_hash_dentry()`, and `hfsplus_compare_dentry()`. Private helpers include `case_fold()`, `hfsplus_compose_lookup()`, `hfsplus_mac2linux_compatibility_check()`, `hfsplus_linux2mac_compatibility_check()`, `asc2unichar()`, `hfsplus_decompose_nonhangul()`, `hfsplus_try_decompose_hangul()`, and `decompose_unichar()`. It uses `hfsplus_unistr`, `hfsplus_attr_unistr`, the NLS table in `hfsplus_sb_info`, and Unicode tables from `tables.c`.

## Control Flow
Raw HFS+ Unicode comparisons first clamp corrupt lengths to maximums, then compare either case-folded nonzero code units or raw 16-bit code units. HFS+-to-Linux conversion optionally composes decomposed HFS+ sequences, handles Hangul composition specially, maps HFS+ slash/NUL semantics to Linux-safe characters for regular names, and emits through the configured NLS `uni2char()` callback. Linux-to-HFS+ conversion decodes NLS characters, maps Linux `:` and U+2400 back to HFS+ slash/NUL for regular names, optionally decomposes through non-Hangul tables or Hangul algorithmic logic, and writes big-endian UTF-16 code units.

Dentry hashing and comparison decode Linux names into Unicode, optionally decompose and case-fold according to superblock flags, skip ignorable folded characters, and feed Linux namehash or lexical comparison results.

## Dependencies
Depends on kernel NLS callbacks, Linux dcache string hashing, KUnit visibility exports, HFS+ mount flags, and the table data in `tables.c`. The behavior also depends on mount-time NLS selection and `HFSPLUS_SB_NODECOMPOSE`/`HFSPLUS_SB_CASEFOLD`.

## Integration Points
`inode.c` registers `hfsplus_hash_dentry()` and `hfsplus_compare_dentry()` as dentry operations. Catalog and attribute code use the conversion/comparison APIs through declarations in `hfsplus_fs.h`. `options.c` controls decomposition and NLS behavior through mount options. `unicode_test.c` directly exercises these functions with mocked superblocks and NLS tables.

## Risks
Name normalization must match HFS+ on-disk ordering; changes can make existing filenames unreachable or collide incorrectly. Length clamping avoids overreads on corrupt strings but logs errors and may still produce surprising comparisons. Xattr names intentionally bypass slash/NUL compatibility conversion, so regular-name and xattr-name paths must not be mixed. NLS conversion failures degrade to `?` except for `-ENAMETOOLONG`, which can create lossy display names.

## Test/Build Signals
KUnit tests in `unicode_test.c` cover case-sensitive and case-insensitive comparison, corrupt lengths, conversion, buffer limits, special-character mappings, decomposition, hashing, comparison, and combined flags. Runtime signals include consistent lookup of names with casefold/decomposition settings, correct handling of `:` versus `/`, and stable hashes for names that compare equal.
