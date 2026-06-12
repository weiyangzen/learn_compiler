# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/gp_hash_table_map_/debug_no_store_hash_fn_imps.hpp

## Purpose
- Validates entry-array invariants for the non-cached-hash probing table specialization.

## Important APIs/Data Structures
- Defines `assert_entry_array_valid(const entry_array, false_type, const char*, int) const`.

## Control Flow
- Walks every slot, checks state transitions, and verifies that every valid key is reflected in the debug repository.

## Dependencies
- Depends on `debug_base::check_key_exists`, entry status tags, and the parent table storage layout.
- Includes: none directly in this file.

## Integration Points
- Included only through `debug_fn_imps.hpp` for `_GLIBCXX_DEBUG` builds.

## Risks
- Can only validate logical presence, not the skipped hash recomputation path; probe-order bugs may escape unless they also affect membership.

## Test/Build Signals
- Header fragment in libstdc++ `pb_ds`; it is compiled through inclusion rather than as a standalone translation unit.
- Primary build path is inclusion from `ext/pb_ds/detail/gp_hash_table_map_/gp_ht_map_.hpp`.
- Debug-only assertions or bookkeeping are enabled under `_GLIBCXX_DEBUG`.
- Macro conditions visible in the file include: PB_DS_CLASS_C_DEC, _GLIBCXX_DEBUG, PB_DS_CLASS_T_DEC, PB_DS_V2F, PB_DS_DEBUG_VERIFY.
- Source size is 75 lines, which is a useful signal for whether this file is a thin shard or a primary implementation header.
