# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/gp_hash_table_map_/erase_fn_imps.hpp

## Purpose
- Implements erase primitives shared by both probing-hash specializations.

## Important APIs/Data Structures
- Defines `erase_entry`, `clear`, `erase_if`, and the public `erase(key)` dispatcher.

## Control Flow
- `erase_entry` destroys or invalidates one live slot, marks it `erased_entry_status`, and notifies the resize policy.
- `clear` scans the table, erases all valid entries, then gives the resize policy a `notify_cleared()` signal.
- `erase_if` linearly filters the table in place and may trigger a no-throw resize afterward.

## Dependencies
- Depends on debug bookkeeping, entry statuses, resize policy notifications, and the specialization-specific `erase_imp` functions.
- Includes: ext/pb_ds/detail/gp_hash_table_map_/erase_no_store_hash_fn_imps.hpp, ext/pb_ds/detail/gp_hash_table_map_/erase_store_hash_fn_imps.hpp.

## Integration Points
- Included by the parent hash-table header to back user-facing erase and clear operations.

## Risks
- Open-addressing tables rely on tombstones; incorrect status transitions here can break later lookups and insertions.

## Test/Build Signals
- Header fragment in libstdc++ `pb_ds`; it is compiled through inclusion rather than as a standalone translation unit.
- Primary build path is inclusion from `ext/pb_ds/detail/gp_hash_table_map_/gp_ht_map_.hpp`.
- Debug-only assertions or bookkeeping are enabled under `_GLIBCXX_DEBUG`.
- Macro conditions visible in the file include: PB_DS_CLASS_C_DEC, PB_DS_CLASS_T_DEC, _GLIBCXX_DEBUG_ASSERT, _GLIBCXX_DEBUG_ONLY, PB_DS_V2F, PB_DS_ASSERT_VALID.
- Source size is 103 lines, which is a useful signal for whether this file is a thin shard or a primary implementation header.
