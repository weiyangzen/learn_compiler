# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/gp_hash_table_map_/debug_fn_imps.hpp

## Purpose
- Provides the top-level debug validator for the general-probing hash table and dispatches to store-hash-specific validation helpers.

## Important APIs/Data Structures
- Defines `assert_valid(const char*, int) const` and includes `debug_no_store_hash_fn_imps.hpp` plus `debug_store_hash_fn_imps.hpp`.

## Control Flow
- Checks aggregate size via `debug_base::check_size`, then verifies each entry array slot according to the current `Store_Hash` mode.

## Dependencies
- Depends on `_GLIBCXX_DEBUG`, `debug_map_base`, entry statuses, and helper files included at the bottom of the header.
- Includes: ext/pb_ds/detail/gp_hash_table_map_/debug_no_store_hash_fn_imps.hpp, ext/pb_ds/detail/gp_hash_table_map_/debug_store_hash_fn_imps.hpp.

## Integration Points
- Called by most public operations through `PB_DS_ASSERT_VALID` when debug mode is enabled.

## Risks
- Validation cost is O(table size) and can dominate debug workloads; if the helper specializations diverge from runtime behavior they can report false failures.

## Test/Build Signals
- Header fragment in libstdc++ `pb_ds`; it is compiled through inclusion rather than as a standalone translation unit.
- Primary build path is inclusion from `ext/pb_ds/detail/gp_hash_table_map_/gp_ht_map_.hpp`.
- Debug-only assertions or bookkeeping are enabled under `_GLIBCXX_DEBUG`.
- Macro conditions visible in the file include: PB_DS_CLASS_C_DEC, _GLIBCXX_DEBUG, PB_DS_CLASS_T_DEC.
- Source size is 59 lines, which is a useful signal for whether this file is a thin shard or a primary implementation header.
