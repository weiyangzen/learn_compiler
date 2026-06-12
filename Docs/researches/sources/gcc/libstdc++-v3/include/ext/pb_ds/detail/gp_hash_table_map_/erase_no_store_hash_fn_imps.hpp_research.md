# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/gp_hash_table_map_/erase_no_store_hash_fn_imps.hpp

## Purpose
- Implements key-based erase for the probing table variant that recomputes hashes instead of caching them in entries.

## Important APIs/Data Structures
- Defines `erase_imp(key_const_reference, false_type)`.

## Control Flow
- Computes the base hash from the key, probes up to `m_num_e` positions, and stops on the first empty slot or matching live slot.
- On a match it calls `erase_entry`, then `do_resize_if_needed_no_throw()`.

## Dependencies
- Depends on `ranged_probe_fn_base`, `hash_eq_fn_base`, entry statuses, and resize-policy search notifications.
- Includes: none directly in this file.

## Integration Points
- Selected by the public `erase` dispatcher when `traits_base::m_store_extra_indicator` is false.

## Risks
- Hash recomputation happens on every lookup/erase probe, so expensive or unstable hash functions directly impact behavior.

## Test/Build Signals
- Header fragment in libstdc++ `pb_ds`; it is compiled through inclusion rather than as a standalone translation unit.
- Primary build path is inclusion from `ext/pb_ds/detail/gp_hash_table_map_/gp_ht_map_.hpp`.
- Debug-only assertions or bookkeeping are enabled under `_GLIBCXX_DEBUG`.
- Macro conditions visible in the file include: PB_DS_CLASS_C_DEC, PB_DS_CLASS_T_DEC, PB_DS_ASSERT_VALID, PB_DS_CHECK_KEY_DOES_NOT_EXIST, PB_DS_V2F, _GLIBCXX_DEBUG_ASSERT.
- Source size is 87 lines, which is a useful signal for whether this file is a thin shard or a primary implementation header.
