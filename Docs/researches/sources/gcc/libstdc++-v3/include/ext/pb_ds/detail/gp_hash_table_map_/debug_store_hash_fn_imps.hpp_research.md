# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/gp_hash_table_map_/debug_store_hash_fn_imps.hpp

## Purpose
- Validates entry-array invariants for the cached-hash probing table specialization.

## Important APIs/Data Structures
- Defines `assert_entry_array_valid(const entry_array, true_type, const char*, int) const`.

## Control Flow
- Per valid entry it checks repository membership and recomputes the current hash to ensure the stored `m_hash` still matches policy output.

## Dependencies
- Depends on `ranged_probe_fn_base`, `debug_base`, and the store-hash entry layout.
- Includes: none directly in this file.

## Integration Points
- Used by `assert_valid()` in debug builds of store-hash containers.

## Risks
- This file is the main guard against stale cached hashes; release builds lose that protection.

## Test/Build Signals
- Header fragment in libstdc++ `pb_ds`; it is compiled through inclusion rather than as a standalone translation unit.
- Primary build path is inclusion from `ext/pb_ds/detail/gp_hash_table_map_/gp_ht_map_.hpp`.
- Debug-only assertions or bookkeeping are enabled under `_GLIBCXX_DEBUG`.
- Macro conditions visible in the file include: PB_DS_CLASS_C_DEC, _GLIBCXX_DEBUG, PB_DS_CLASS_T_DEC, PB_DS_V2F, PB_DS_DEBUG_VERIFY.
- Source size is 81 lines, which is a useful signal for whether this file is a thin shard or a primary implementation header.
