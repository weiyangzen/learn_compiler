# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/gp_hash_table_map_/insert_store_hash_fn_imps.hpp

## Purpose
- Implements insertion probing for the table variant that caches hashes in entries.

## Important APIs/Data Structures
- Defines `find_ins_pos(key_const_reference, true_type)` returning a `(position, raw_hash)` pair, plus `insert_imp(const_reference, true_type)`.

## Control Flow
- The probe loop computes the raw hash once, tracks the first erased slot as a fallback insertion position, and stops early on an equal live entry.
- On a missing key, `insert_imp` passes both slot and raw hash to `insert_new_imp` so the new entry stores the cached hash.

## Dependencies
- Depends on `hash_eq_fn_base`, `ranged_probe_fn_base`, tombstone semantics, and the store-hash entry layout.
- Includes: none directly in this file.

## Integration Points
- Used by cached-hash map/set instantiations selected through the traits indicator.

## Risks
- Subtle mistakes in raw-hash reuse would create entries whose cached hash disagrees with future probe paths.

## Test/Build Signals
- Header fragment in libstdc++ `pb_ds`; it is compiled through inclusion rather than as a standalone translation unit.
- Primary build path is inclusion from `ext/pb_ds/detail/gp_hash_table_map_/gp_ht_map_.hpp`.
- Debug-only assertions or bookkeeping are enabled under `_GLIBCXX_DEBUG`.
- Macro conditions visible in the file include: PB_DS_CLASS_C_DEC, PB_DS_CLASS_T_DEC, PB_DS_ASSERT_VALID, PB_DS_CHECK_KEY_DOES_NOT_EXIST, PB_DS_V2F, PB_DS_CHECK_KEY_EXISTS.
- Source size is 121 lines, which is a useful signal for whether this file is a thin shard or a primary implementation header.
