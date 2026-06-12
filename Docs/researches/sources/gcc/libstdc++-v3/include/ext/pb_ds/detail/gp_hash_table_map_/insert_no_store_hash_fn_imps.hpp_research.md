# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/gp_hash_table_map_/insert_no_store_hash_fn_imps.hpp

## Purpose
- Implements insertion probing for the table variant that does not cache hashes in entries.

## Important APIs/Data Structures
- Defines `find_ins_pos(key_const_reference, false_type)` and `insert_imp(const_reference, false_type)`.

## Control Flow
- `find_ins_pos` computes the initial hash, probes until it finds an empty slot, a tombstone candidate, or an existing equal key, and emits resize-policy search notifications.
- `insert_imp` reuses the discovered slot if present or delegates to `insert_new_imp` for actual construction.

## Dependencies
- Depends on ranged probing, equality comparison, entry statuses, debug key checks, and `insert_new_imp`.
- Includes: none directly in this file.

## Integration Points
- Selected for map/set instantiations where `Store_Hash` is false.

## Risks
- Tombstone reuse rules must remain consistent with erase and resize behavior or the probe sequence will become inconsistent.

## Test/Build Signals
- Header fragment in libstdc++ `pb_ds`; it is compiled through inclusion rather than as a standalone translation unit.
- Primary build path is inclusion from `ext/pb_ds/detail/gp_hash_table_map_/gp_ht_map_.hpp`.
- Debug-only assertions or bookkeeping are enabled under `_GLIBCXX_DEBUG`.
- Macro conditions visible in the file include: PB_DS_CLASS_C_DEC, PB_DS_CLASS_T_DEC, _GLIBCXX_DEBUG_ASSERT, PB_DS_CHECK_KEY_DOES_NOT_EXIST, PB_DS_V2F, PB_DS_CHECK_KEY_EXISTS.
- Source size is 114 lines, which is a useful signal for whether this file is a thin shard or a primary implementation header.
