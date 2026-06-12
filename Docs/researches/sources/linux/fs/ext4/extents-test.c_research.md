# Research: sources/linux/fs/ext4/extents-test.c

## Purpose
`extents-test.c` is a KUnit suite for ext4 extent split and conversion behavior. It validates direct `ext4_split_convert_extents()` test-hook behavior and higher-level `ext4_map_query_blocks()` plus `ext4_map_create_blocks()` behavior for initialized-to-unwritten and unwritten-to-initialized conversions, including fallback zeroout behavior when extent insertion fails.

## Important APIs and Data Structures
The fixture state is held in global `struct kunit_ctx`, which stores a mock `struct ext4_inode_info` and a byte buffer representing the data blocks for zeroout checks. `struct kunit_ext_state` describes expected extent tree entries, and `struct kunit_ext_data_state` describes expected contents of the mock data buffer. `struct kunit_ext_test_param` drives each parameterized case with a description, test type, starting written/unwritten state, split flags, split map, zeroout controls, expected extents, and expected data segments.

Important local functions include `extents_kunit_init()`, `extents_kunit_exit()`, `test_split_convert()`, `ext4_map_create_blocks_helper()`, `check_buffer()`, and stubs for `__ext4_ext_dirty()`, `ext4_ext_insert_extent()`, `ext4_ext_zeroout()`, and `ext4_issue_zeroout()`. The suite registers three parameter arrays: `test_split_convert_params`, `test_convert_initialized_params`, and `test_handle_unwritten_params`.

## Control Flow
Suite initialization allocates an `ext4_sb_info`, obtains a synthetic superblock with `sget()`, sets a 4 KiB block size, optionally enables zeroout by setting `s_extent_max_zeroout_kb`, registers the extent-status shrinker, allocates a mock ext4 inode, initializes the extent-status tree and locks, marks the inode extent-based, allocates a three-block mock data buffer filled with `X`, and constructs a depth-0 extent tree with one extent covering logical blocks `10..13` mapped to physical blocks `100..103`. Depending on the parameter, that initial extent is marked unwritten or initialized and inserted into the extent-status cache.

Each test optionally activates a static stub that makes `ext4_ext_insert_extent()` fail with `-ENOSPC`, forcing the zeroout fallback. It verifies the initial tree and buffer, builds a split map from the parameter, and either calls `ext4_split_convert_extents_test()` directly or simulates a higher-level map path by calling `ext4_map_query_blocks()` followed by `ext4_map_create_blocks()`. It then re-finds the first extent, compares all expected on-disk extent states, optionally checks the extent-status cache for high-level map tests, and finally verifies expected zeroed versus untouched ranges in the mock data buffer.

## Dependencies
The test depends on KUnit, KUnit static stubs, Linux allocation helpers, `ext4.h`, `ext4_extents.h`, extent-status cache functions, test-only exports enabled by `CONFIG_EXT4_KUNIT_TESTS`, and the ext4 implementation functions under test. It also requires static-stub support for replacing internal ext4 functions in the test module.

## Integration Points
The suite is registered with `kunit_test_suites(&extents_test_suite)` under the name `ext4_extents_test`. It consumes test-only symbols declared in `ext4_extents.h` and export support from `ext4.h`. The tests exercise the extent code's interaction with extent-status cache updates, zeroout helpers, extent insertion, and map-block flag handling. The synthetic filesystem type and superblock let the test run without mounting a real ext4 filesystem.

## Risks
The fixture is intentionally minimal, so it can miss bugs that require deeper extent trees, real journal handles, real buffer heads, bigalloc, checksums, delayed allocation accounting, or writeback concurrency. The global `k_ctx` assumes one active KUnit case at a time. Static stubs can hide dependencies that production code needs, especially around dirtying metadata and zeroout I/O errors. Expected zeroout behavior is sensitive to the exact fallback policy in extents code; legitimate changes to that policy will require parameter updates. High-level map tests only simulate part of `ext4_map_blocks()` to avoid unrelated mocking.

## Test and Build Signals
Build signals require `CONFIG_EXT4_KUNIT_TESTS`, KUnit, and static-stub support, plus ext4 symbols exported for the test module. Runtime success is the `ext4_extents_test` KUnit suite passing all parameterized cases. Useful failure signals include mismatched extent logical block, length, or unwritten state; extent-status cache desynchronization; unexpected data buffer corruption; and initialization failures from shrinker registration, synthetic superblock allocation, or fixture memory allocation.
