# Research: sources/linux/fs/btrfs/accessors.h

## Purpose
This header defines the primary typed accessor layer for Btrfs on-disk metadata structures. It generates inline getters/setters for fields in extent buffers, stack-resident disk structures, headers, tree nodes, leaf items, keys, chunks, inodes, roots, superblocks, qgroups, verity descriptors, and remap items.

## Important APIs/Data Structures
- Generic macros: `BTRFS_SETGET_FUNCS`, `BTRFS_SETGET_HEADER_FUNCS`, `BTRFS_SETGET_STACK_FUNCS`, `read_eb_member()`, and `write_eb_member()`.
- Declared out-of-line scalar APIs: `btrfs_get_8/16/32/64()` and `btrfs_set_8/16/32/64()`.
- Key helpers include `btrfs_disk_key_to_cpu()`, `btrfs_cpu_key_to_disk()`, `btrfs_node_key_to_cpu()`, `btrfs_item_key_to_cpu()`, and `btrfs_dir_item_key_to_cpu()`.
- Structural helpers include `btrfs_stripe_nr()`, `btrfs_item_nr()`, `btrfs_item_ptr()`, and `btrfs_item_ptr_offset()`.
- Header helpers include `btrfs_header_flag()`, `btrfs_set_header_flag()`, `btrfs_clear_header_flag()`, `btrfs_header_backref_rev()`, and `btrfs_is_leaf()`.

## Control Flow
Most behavior is compile-time macro expansion. Field-specific extent-buffer accessors call the out-of-line scalar functions with a typed field offset and a static size assertion. Header accessors read from the first folio at the header offset. Stack accessors use unaligned little-endian helpers directly on in-memory disk-format structs. Key conversion takes an optimized `memcpy()` path on little-endian builds and explicit field conversion elsewhere.

Item/node helpers calculate offsets from Btrfs leaf/node layout and then delegate to scalar or bulk extent-buffer access. `btrfs_extent_inline_ref_size()` branches on inline-ref item type to return the encoded size expected by extent-tree logic.

## Dependencies
The header depends on Btrfs on-disk structures from `uapi/linux/btrfs_tree.h`, `struct extent_buffer` and extent-buffer I/O helpers, `struct btrfs_fs_info` fields such as sectorsize, unaligned access helpers, endian helpers, and core compiler/build assertions.

## Integration Points
This is a high-fanout internal API included by Btrfs metadata code. It is coupled to `accessors.c` for scalar reads/writes and to the exact layout of UAPI Btrfs tree structures. The Makefile always builds `accessors.o`, making these declarations available for core Btrfs.

## Risks
- Any mismatch between field width and generated accessor width corrupts on-disk metadata; `static_assert()` mitigates this for generated field accessors.
- The pointer-as-offset pattern requires callers to avoid treating item pointers as real kernel pointers.
- Header accessors assume the header lives in the first folio at `offset_in_page(eb->start)`.
- The provided source contains a duplicated `return btrfs_stripe_devid(...)` in `btrfs_stripe_devid_nr()`; the second return is unreachable and should be treated as a maintenance warning.
- Endian-optimized key conversion must remain equivalent to explicit conversion.

## Test/Build Signals
Signals include successful Btrfs builds on little-endian and big-endian targets, sparse/compiler warnings for accessor types, extent-buffer sanity tests, tree-checker coverage, metadata read/write tests, and tests for leaf item pointer arithmetic and inline extent-ref sizing.
