# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/gp_hash_table_map_/info_fn_imps.hpp

## Purpose
- Supplies constant-time size, max-size, and emptiness accessors for the probing hash table.

## Important APIs/Data Structures
- Defines `size()`, `max_size()`, and `empty()` in terms of `m_num_used_e` and the entry allocator.

## Control Flow
- Each accessor is a direct read; there is no probing or traversal.

## Dependencies
- Depends on correct maintenance of `m_num_used_e` elsewhere in insert/erase/resize paths.
- Includes: none directly in this file.

## Integration Points
- Included by `gp_ht_map_.hpp` to satisfy the standard container-style information API.

## Risks
- Any accounting bug elsewhere surfaces here as stale user-visible size information.

## Test/Build Signals
- Header fragment in libstdc++ `pb_ds`; it is compiled through inclusion rather than as a standalone translation unit.
- Primary build path is inclusion from `ext/pb_ds/detail/gp_hash_table_map_/gp_ht_map_.hpp`.
- Macro conditions visible in the file include: PB_DS_CLASS_C_DEC, PB_DS_CLASS_T_DEC, _GLIBCXX_NODISCARD.
- This header is declaration-heavy or sample-oriented; successful use depends on definitions supplied elsewhere or by the user.
- Source size is 62 lines, which is a useful signal for whether this file is a thin shard or a primary implementation header.
