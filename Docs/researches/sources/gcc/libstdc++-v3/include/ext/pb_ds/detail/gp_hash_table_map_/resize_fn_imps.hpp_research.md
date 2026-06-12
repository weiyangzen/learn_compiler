# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/gp_hash_table_map_/resize_fn_imps.hpp

## Purpose
- Implements table-growth and table-shrink orchestration for the probing hash table.

## Important APIs/Data Structures
- Defines `do_resize_if_needed`, `do_resize`, `do_resize_if_needed_no_throw`, and the two overloads of `resize_imp`.

## Control Flow
- Resize policy callbacks determine when to grow or shrink and what target size to request.
- `resize_imp(size_type)` allocates a fresh entry array, reinitializes slot states, reassigns valid entries into the new array, then swaps storage.
- The reassignment of each live slot is delegated to the store-hash-specific helper file.

## Dependencies
- Depends on allocator support, resize-policy APIs, and `resize_no_store_hash_fn_imps.hpp` / `resize_store_hash_fn_imps.hpp`.
- Includes: ext/pb_ds/detail/gp_hash_table_map_/resize_no_store_hash_fn_imps.hpp, ext/pb_ds/detail/gp_hash_table_map_/resize_store_hash_fn_imps.hpp.

## Integration Points
- Called from insert/erase paths and from explicit resize requests via the resize policy.

## Risks
- Rehashing is the most failure-prone path because it combines allocation, probe-sequence recomputation, and entry-state migration.

## Test/Build Signals
- Header fragment in libstdc++ `pb_ds`; it is compiled through inclusion rather than as a standalone translation unit.
- Primary build path is inclusion from `ext/pb_ds/detail/gp_hash_table_map_/gp_ht_map_.hpp`.
- Debug-only assertions or bookkeeping are enabled under `_GLIBCXX_DEBUG`.
- Macro conditions visible in the file include: PB_DS_CLASS_C_DEC, PB_DS_CLASS_T_DEC, PB_DS_ASSERT_VALID, PB_DS_REGRESSION, _GLIBCXX_DEBUG_ONLY.
- Source size is 142 lines, which is a useful signal for whether this file is a thin shard or a primary implementation header.
