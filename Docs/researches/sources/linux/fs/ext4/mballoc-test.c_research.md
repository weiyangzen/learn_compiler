# Research: sources/linux/fs/ext4/mballoc-test.c

## Purpose
This file is a KUnit test module for ext4 multiblock allocation internals. It constructs a minimal synthetic ext4 superblock, replaces selected filesystem callbacks with static stubs, and verifies allocator bitmap, buddy, allocation, free, and diskspace-marking behavior across several block and cluster layouts.

## Important APIs and Data Structures
The test harness uses KUnit entry points `mbt_kunit_init()`, `mbt_kunit_exit()`, `mbt_test_cases`, `mbt_test_suite`, and `kunit_test_suites()`. The synthetic filesystem state is represented by `struct mbt_ext4_super_block`, which embeds `struct ext4_super_block`, `struct ext4_sb_info`, and `struct mbt_ctx`. Per-group state is represented by `struct mbt_grp_ctx`, containing a block bitmap buffer head, a group descriptor, and a placeholder group descriptor buffer head.

`struct mbt_ext4_block_layout` parameterizes block size, cluster size, blocks per group, group count, and descriptor size. `mbt_test_layouts` exercises 1 KiB, 4 KiB, and 64 KiB blocks with the same cluster ratio and group geometry.

The tests target allocator internals exposed through test wrappers such as `ext4_mb_new_blocks_simple_test()`, `ext4_free_blocks_simple_test()`, `ext4_mb_mark_diskspace_used_test()`, `ext4_mb_generate_buddy_test()`, `ext4_mb_load_buddy_test()`, `mb_mark_used_test()`, `mb_free_blocks_test()`, and `ext4_mb_unload_buddy_test()`.

## Control Flow
Each parameterized KUnit case starts in `mbt_kunit_init()`. The init path allocates a synthetic superblock with `sget()`, creates ext4-private state, initializes blockgroup locks, fills layout-derived ext4 fields, allocates one bitmap and descriptor context per group, activates static stubs for bitmap reads, bitmap waits, group descriptor lookup, and bitmap mutation, then calls `ext4_mb_init()` through `mbt_mb_init()`.

The static stubs redirect allocator I/O into in-memory test state. `ext4_read_block_bitmap_nowait_stub()` returns the group's synthetic bitmap buffer, `ext4_wait_block_bitmap_stub()` marks the buffer uptodate and verified, `ext4_get_group_desc_stub()` returns the synthetic group descriptor, and `ext4_mb_mark_context_stub()` sets or clears bits in the synthetic bitmap.

`test_new_blocks_simple()` verifies goal allocation, next-cluster allocation in the goal group, fallback to a later group, fallback to an earlier group, and failure when all groups are full. `test_free_blocks_simple()` marks all clusters used, frees generated ranges in the goal group, and validates that only the expected range becomes free. `test_mark_diskspace_used()` clears the goal bitmap, marks generated ranges used, and checks that the marked region is exactly represented.

Buddy tests generate an independent expected buddy tree with `mbt_generate_buddy()`, compare it with ext4-generated buddy state, and validate `struct ext4_group_info` counters. `test_mb_mark_used()` and `test_mb_free_blocks()` load an ext4 buddy, apply range updates under group lock, regenerate expected state from a reference bitmap, and compare buddy bytes plus group metadata. `test_mb_mark_used_cost()` repeats mark/free cycles for a large count and reports elapsed jiffies as a slow performance signal.

`mbt_kunit_exit()` releases multiblock allocator state, percpu counters, synthetic bitmaps, block-device placeholders, and the synthetic superblock.

## Dependencies
The file depends on KUnit, KUnit static stubs, random range generation, ext4 core structures, and mballoc internals. It relies on test-only wrapper symbols from ext4 mballoc code, plus bitmap helpers such as `mb_set_bits()`, `mb_clear_bits_test()`, `mb_find_next_zero_bit_test()`, and `mb_find_next_bit_test()`.

The synthetic mount state must provide enough VFS and ext4 infrastructure for `ext4_mb_init()` and buddy cache code, including `super_operations` for inode allocation/free, fake block-device and request-queue objects, `s_inodes`, blockgroup locks, group descriptors, percpu free and dirty cluster counters, and consistent block/cluster geometry.

## Integration Points
This test module integrates with ext4's internal test build rather than the normal mounted filesystem path. Static stubs isolate allocator logic from disk I/O while still exercising the production allocator's bitmap and buddy code. The suite name is `ext4_mballoc_test`, and cases are parameterized by `mbt_layouts_gen_params`.

The test cases directly validate allocator helper behavior used by normal ext4 block allocation and freeing. They also exercise the relationship between on-disk bitmaps, buddy cache bytes, and `ext4_group_info` aggregate fields such as first free cluster, free count, fragment count, largest free order, and per-order counters.

## Risks
The harness is intentionally synthetic, so it can miss bugs that require real journal handles, real buffer I/O, mounted filesystem state, flex_bg placement, delayed allocation context, or full quota interactions. Randomized ranges improve variation but can make failures harder to reproduce unless the KUnit run records enough seed context.

Several tests skip zero-length ranges because the underlying production helpers warn or bug on zero length. That preserves test stability but leaves input validation expectations outside this suite. Buddy-cache tests skip layouts whose block size exceeds `PAGE_SIZE`, so 64 KiB block coverage depends on the architecture page size.

The independent buddy generator is a useful oracle, but it mirrors ext4 allocator assumptions. If both the production code and test oracle share a flawed interpretation of buddy ordering or counters, the bytewise comparisons may still pass. The performance test reports jiffies but does not assert a threshold, so it is a trend signal rather than a regression gate.

## Test and Build Signals
Build coverage requires KUnit, static-stub support, ext4 mballoc test wrappers, and module support for `MODULE_LICENSE("GPL")`. Successful initialization demonstrates that the synthetic superblock layout is sufficient for `ext4_mb_init()`, buddy cache setup, and percpu cluster counters.

Runtime signals are KUnit pass/fail results for `test_new_blocks_simple`, `test_free_blocks_simple`, `test_mb_generate_buddy`, `test_mb_mark_used`, `test_mb_free_blocks`, `test_mark_diskspace_used`, and the slow `test_mb_mark_used_cost`. Useful failure details include assertion messages for unexpected allocation locations, free blocks in the wrong group, mismatched buddy bytes, and mismatched `bb_counters` entries.
