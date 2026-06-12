# Research: sources/linux/fs/ext4/mballoc.h

## Purpose

`mballoc.h` is the private interface and data model for ext4 multiblock allocation. It defines allocator tunables, debug helpers, the allocation/preallocation/free-space structures shared with `mballoc.c`, inline conversion helpers, the free-extent query callback contract, and KUnit test-only prototypes.

The header is intentionally allocator-specific: it includes ext4 and journaling headers and exposes only the pieces needed by ext4 allocation, free-space query, bitmap marking, and tests.

## Important APIs and Data Structures

- `mb_debug(sb, fmt, ...)`: dynamic debug wrapper enabled by `CONFIG_EXT4_DEBUG`; otherwise compiles to `no_printk()`.
- Default tunables: `MB_DEFAULT_MAX_TO_SCAN`, `MB_DEFAULT_MIN_TO_SCAN`, `MB_DEFAULT_STATS`, `MB_DEFAULT_STREAM_THRESHOLD`, `MB_DEFAULT_ORDER2_REQS`, `MB_DEFAULT_GROUP_PREALLOC`, `MB_DEFAULT_LINEAR_LIMIT`, `MB_DEFAULT_LINEAR_SCAN_THRESHOLD`, and `MB_DEFAULT_BEST_AVAIL_TRIM_ORDER`.
- `MB_NUM_ORDERS(sb)`: computes the number of valid buddy orders as `s_blocksize_bits + 2`.
- `struct ext4_free_data`: records transaction-delayed freed extents. It has a superblock list node, a per-group rbtree node, group/start/count fields in clusters, and the freeing transaction id.
- `struct ext4_prealloc_space`: describes either inode or locality-group preallocation. It carries object linkage, group linkage, temporary/RCU linkage, lock/reference/deleted state, physical and logical starts, length/free counts in clusters, type, owning lock pointer, and optional inode pointer.
- `MB_INODE_PA` and `MB_GROUP_PA`: classify preallocation ownership.
- `struct ext4_free_extent`: compact representation of an allocation candidate or result: logical start, group-local cluster start, group number, and cluster length.
- `struct ext4_locality_group`: per-CPU group preallocation state with a mutex, hash buckets indexed by `fls(pa_free)-1`, and a spinlock.
- `struct ext4_allocation_context`: full in-flight allocation state. It stores the inode/superblock, original/goal/best/found extents, original normalized goal length, prefetch counters, flags, criteria, scan statistics, chosen PA/locality group, and pinned bitmap/buddy folios.
- `AC_STATUS_CONTINUE`, `AC_STATUS_FOUND`, and `AC_STATUS_BREAK`: allocator state machine statuses.
- `struct ext4_buddy`: loaded group buddy view with buddy and bitmap folios/pointers, group info, superblock, blocksize bits, and group number.
- `ext4_grp_offs_to_block()`: converts a group-local free extent to a filesystem physical block.
- `extent_logical_end()` and `pa_logical_end()`: compute logical end offsets using `loff_t` to avoid overflow.
- `ext4_mballoc_query_range_fn` and `ext4_mballoc_query_range()`: callback type and exported query function for walking free extents in a group.
- `ext4_mb_mark_context()`: exported bitmap/context mutator used outside the main allocator as well as inside tests.
- KUnit prototypes under `CONFIG_EXT4_KUNIT_TESTS`: expose focused allocator internals for test modules.

## Control Flow

The header does not implement allocator control flow, but it encodes the state transitions used by `mballoc.c`. Allocation code initializes an `ext4_allocation_context` from an allocation request, fills `ac_o_ex`, normalizes into `ac_g_ex`, records the best scanned result in `ac_b_ex`, and sets `ac_status` as the scan progresses. When a loaded group is needed, the allocator populates an `ext4_buddy` with folio-backed bitmap and buddy pointers.

Preallocation flow is represented by `struct ext4_prealloc_space`. Inode preallocations use an rbtree node keyed by logical block start; locality-group preallocations use list buckets. Both types also join `bb_prealloc_list` in `struct ext4_group_info` through `pa_group_list`, which lets buddy generation and discard paths account for them. `pa_count`, `pa_lock`, and `pa_deleted` drive lifetime and race handling.

Free-after-commit flow is represented by `struct ext4_free_data`. When ext4 must not immediately reuse freed clusters, mballoc records the range in a per-group rbtree and a transaction-indexed list. Commit processing later removes those entries and returns the clusters to reusable buddy state.

## Dependencies

The header includes broad kernel and ext4 dependencies: time, VFS, name lookup, quota operations, buffer heads, modules, swap, procfs, page cache, seq files, block devices, mutexes, `ext4_jbd2.h`, and `ext4.h`. This reflects that allocator state touches journaling, quota, proc reporting, block device operations, and core ext4 metadata.

The structures rely on kernel list, rbtree, RCU, spinlock, rwlock, atomic, mutex, folio, and filesystem block types. Logical/physical block types and cluster conversion macros come from ext4 headers.

## Integration Points

`mballoc.c` is the primary implementation consumer. Other ext4 files can use the exported query and bitmap-marking declarations to inspect or mutate free-space state without knowing the allocator internals. Test code uses the KUnit prototypes to call otherwise internal bitmap, buddy, simple allocation, and free helpers.

The header's `ext4_allocation_context` and `ext4_buddy` definitions also determine what tracepoints and debug reporting can inspect, because allocation history and scan statistics live directly in those structures.

## Risks

- The header exposes lock pointers inside `struct ext4_prealloc_space`; callers must know whether they are operating on inode PA or group PA before locking or unlinking.
- Several length fields are in clusters, while logical APIs and some helpers operate in blocks. Misusing `EXT4_C2B`, `EXT4_B2C`, or `EXT4_NUM_B2C` around these structures can corrupt allocation accounting.
- `pa_logical_end()` and `extent_logical_end()` use `loff_t` because ext4 logical block ranges can overflow narrower block types; new code should preserve that pattern.
- `struct ext4_allocation_context` pins folios and PA references during allocation. Cleanup paths must release every populated pointer based on flags and status.
- KUnit-only prototypes should stay guarded by `CONFIG_EXT4_KUNIT_TESTS`; leaking internal helpers into normal builds would increase ABI-like coupling inside ext4.

## Test and Build Signals

Build-time signals include `CONFIG_EXT4_DEBUG`, which changes `mb_debug()` behavior, and `CONFIG_EXT4_KUNIT_TESTS`, which exposes allocator internals for tests. The existence of test-only prototypes for bit operations, buddy generation/load/unload, simple allocation, diskspace marking, and block freeing shows that allocator correctness is expected to be validated at a low level.

Because the header includes many kernel subsystems, compile failures here usually surface as broad ext4 build failures rather than isolated allocator failures. Type mismatches in cluster/block fields, missing struct members, or incorrect test guards are especially visible during ext4 and KUnit builds.
