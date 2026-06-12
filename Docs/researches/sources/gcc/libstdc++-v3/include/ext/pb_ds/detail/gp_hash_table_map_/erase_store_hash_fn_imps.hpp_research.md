# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/gp_hash_table_map_/erase_store_hash_fn_imps.hpp

## Purpose
- Implements key-based erase for the probing table variant that caches hashes in entries.

## Important APIs/Data Structures
- Defines `erase_imp(key_const_reference, true_type)`.

## Control Flow
- Computes `(bucket_seed, raw_hash)` once, probes using the cached raw hash, and compares entries with `hash_eq_fn_base`.
- Successful removal marks a tombstone and then attempts a no-throw resize.

## Dependencies
- Depends on cached `m_hash` fields, ranged probe policy, equality helper, and resize callbacks.
- Includes: none directly in this file.

## Integration Points
- Selected by the public erase dispatcher in store-hash instantiations.

## Risks
- Cached-hash corruption can cause missed matches or remove the wrong entry if equality is inconsistent.

## Test/Build Signals
- Header fragment in libstdc++ `pb_ds`; it is compiled through inclusion rather than as a standalone translation unit.
- Primary build path is inclusion from `ext/pb_ds/detail/gp_hash_table_map_/gp_ht_map_.hpp`.
- Debug-only assertions or bookkeeping are enabled under `_GLIBCXX_DEBUG`.
- Macro conditions visible in the file include: PB_DS_CLASS_C_DEC, PB_DS_CLASS_T_DEC, PB_DS_CHECK_KEY_DOES_NOT_EXIST, PB_DS_V2F, _GLIBCXX_DEBUG_ASSERT.
- Source size is 88 lines, which is a useful signal for whether this file is a thin shard or a primary implementation header.
