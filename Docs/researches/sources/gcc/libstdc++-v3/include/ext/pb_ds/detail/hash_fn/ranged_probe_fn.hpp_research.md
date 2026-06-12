# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/hash_fn/ranged_probe_fn.hpp

## Purpose
- Defines a unified probing adaptor that composes raw hashing, probe offsets, and range reduction across store-hash modes.

## Important APIs/Data Structures
- Provides `ranged_probe_fn` specializations that expose initial-position and subsequent-probe overloads, plus cached-hash-aware helpers in store-hash mode.

## Control Flow
- Initial lookup computes a base hash and reduces it into range; collision handling adds a `Probe_Fn` offset and re-applies the combiner.
- Constructors keep the combiner updated with current table size.

## Dependencies
- Depends on the contracts of `Hash_Fn`, `Comb_Probe_Fn`, `Probe_Fn`, debug assertions, and allocator-derived key references.
- Includes: utility, debug/debug.h.

## Integration Points
- Inherited directly by `gp_ht_map_` so the container can express probing via one base interface.

## Risks
- Probe correctness requires all constituent policies to agree on how table size changes affect reachable slots.

## Test/Build Signals
- Header fragment in libstdc++ `pb_ds`; it is compiled through inclusion rather than as a standalone translation unit.
- Debug-only assertions or bookkeeping are enabled under `_GLIBCXX_DEBUG`.
- Macro conditions visible in the file include: PB_DS_RANGED_PROBE_FN_HPP, PB_DS_CLASS_T_DEC, PB_DS_CLASS_C_DEC, _GLIBCXX_DEBUG, _GLIBCXX_DEBUG_ASSERT.
- Source size is 327 lines, which is a useful signal for whether this file is a thin shard or a primary implementation header.
