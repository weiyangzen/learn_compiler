# Research: sources/linux/fs/hfsplus/unicode_test.c

## Purpose
Provides KUnit coverage for the HFS+ Unicode string, conversion, hashing, and dentry-comparison functions implemented in `unicode.c`.

## Important APIs/Data Structures
Defines mock helpers `setup_mock_str_env()`, `free_mock_str_env()`, `create_unistr()`, `corrupt_unistr()`, `setup_mock_sb()`, `free_mock_sb()`, `test_uni2char()`, `test_char2uni()`, `setup_mock_dentry()`, and `create_qstr()`. Test scaffolding includes `struct test_mock_string_env`, `struct test_mock_sb`, a static mock dentry, `hfsplus_unicode_test_cases[]`, and `hfsplus_unicode_test_suite`. It imports the KUnit-visible namespace for Unicode functions exported with `EXPORT_SYMBOL_IF_KUNIT`.

## Control Flow
Each test constructs simple HFS+ Unicode strings or a mocked superblock/NLS environment, invokes a Unicode API, and checks return values, output lengths, hashes, or comparison results. The suite groups tests for `hfsplus_strcasecmp()`, `hfsplus_strcmp()`, edge and boundary cases, `uni2asc`, `asc2uni`, decomposition behavior, dentry hashing, and dentry comparison. The final `kunit_test_suite()` macro registers the suite named `hfsplus_unicode`.

## Dependencies
Depends on KUnit, NLS interfaces, dcache/qstr helpers, string hashing, `hfsplus_fs.h`, and KUnit-visible exports from `unicode.c`. It also depends indirectly on `tables.c` because the functions under test perform table-driven case folding and normalization.

## Integration Points
The tests validate behavior used by `inode.c` dentry operations and by catalog/attribute name conversion paths declared in `hfsplus_fs.h`. The mocked `hfsplus_sb_info` fields exercise mount-option flags such as `HFSPLUS_SB_CASEFOLD` and `HFSPLUS_SB_NODECOMPOSE` without mounting a real filesystem.

## Risks
Mock NLS callbacks are intentionally simple and may not expose multibyte charset issues from real NLS tables. Static mock dentry/superblock setup must remain aligned with VFS expectations as kernel structures evolve. Tests cover many edge cases but do not validate on-disk catalog ordering against real HFS+ images.

## Test/Build Signals
The direct signal is a passing KUnit suite named `hfsplus_unicode`. Build requires `unicode.c` to export the tested symbols under `EXPORTED_FOR_KUNIT_TESTING`, the HFS+ Unicode tables to link, and the suite to compile with the HFS+ KUnit configuration.
