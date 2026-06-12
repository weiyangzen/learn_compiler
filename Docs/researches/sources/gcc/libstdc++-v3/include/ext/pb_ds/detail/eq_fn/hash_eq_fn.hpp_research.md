# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/eq_fn/hash_eq_fn.hpp

## Purpose
- Defines equality helpers for hash containers, with separate specializations for configurations that do or do not cache hash values in entries.

## Important APIs/Data Structures
- Primary template `hash_eq_fn<Key, Eq_Fn, _Alloc, Store_Hash>` is specialized for `false` and `true`.
- The `false` specialization exposes `operator()(lhs_key, rhs_key)` and forwards directly to `Eq_Fn`.
- The `true` specialization exposes `operator()(lhs_key, lhs_hash, rhs_key, rhs_hash)` and first checks hash equality before invoking `Eq_Fn`.

## Control Flow
- No-store mode performs pure key equality.
- Store-hash mode rejects mismatched cached hashes early and uses a debug assertion to verify that equal keys never carry different hashes.

## Dependencies
- Depends on allocator rebind traits for key reference types and on the user-supplied `Eq_Fn` semantics.
- Includes: utility, ext/pb_ds/detail/types_traits.hpp, debug/debug.h.

## Integration Points
- Inherited by `gp_ht_map_` and similar hash-table backends as the canonical equality layer beneath probe/resize code.

## Risks
- Cached-hash mode assumes the hash function is stable for the lifetime of stored keys.
- If `Eq_Fn` and the hash function disagree, debug builds may fail assertions and release builds may degrade into hard-to-diagnose lookup bugs.

## Test/Build Signals
- Header fragment in libstdc++ `pb_ds`; it is compiled through inclusion rather than as a standalone translation unit.
- Debug-only assertions or bookkeeping are enabled under `_GLIBCXX_DEBUG`.
- Macro conditions visible in the file include: PB_DS_HASH_EQ_FN_HPP, _GLIBCXX_DEBUG_ASSERT.
- Source size is 111 lines, which is a useful signal for whether this file is a thin shard or a primary implementation header.
