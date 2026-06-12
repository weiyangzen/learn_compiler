# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/pat_trie_/synth_access_traits.hpp
## Purpose
Adapts user-supplied element access traits into a uniform lexicographic key/prefix comparison interface that the Patricia trie can use for both set and map value layouts.

## Important APIs/Data Structures
`equal_prefixes` compares two prefix iterator ranges.
`equal_keys` and `cmp_keys` lift prefix comparisons to full keys.
`cmp_prefixes` performs lexicographic ordering over element-position iterators.
`extract_key` selects either the whole value for set mode or `first` for map mode using the `Set` boolean template parameter.
The type stores no additional runtime state beyond the inherited access-traits base.

## Control Flow
Comparisons walk element iterators until a mismatch or exhaustion point. The `compare_after` flag controls whether a shorter fully matched prefix should be considered less-than or equal in the caller’s context. Compile-time dispatch through `integral_constant<int, Set>` selects the correct key extraction behavior.

## Dependencies
Depends on PBDS type utilities and on a user-provided access-traits type exposing `begin`, `end`, `e_pos`, and related iterator metadata.

## Integration Points
This adapter is embedded as a base class in `pat_trie_.hpp`, consumed by `pat_trie_base.hpp` navigation routines, and used by find/insert/split/join logic to make all prefix decisions.

## Risks
Any mismatch between the synthetic comparison semantics and the user’s intended key order would destabilize the entire trie. Because ordering is defined over element-position iterators, unusual access-traits implementations could create subtle lexicographic anomalies.

## Test/Build Signals
Signals are successful instantiation for both set and map forms and correct ordering/equality behavior on keys with shared prefixes, different lengths, and first differing elements.
