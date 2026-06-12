# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/pat_trie_/info_fn_imps.hpp
## Purpose
Provides constant-time status queries for the Patricia trie.

## Important APIs/Data Structures
`empty()` checks `m_size == 0`.
`size()` returns the cached leaf count.
`max_size()` forwards to the internal-node allocator.

## Control Flow
No structural traversal; all three functions are straightforward scalar/allocator accessors.

## Dependencies
Depends on the scalar `m_size` field and the static internal-node allocator declared by the main trie class.

## Integration Points
Used pervasively by split, join, lookup, and iterator helpers when deciding between empty and non-empty fast paths.

## Risks
Low direct risk, but stale `m_size` would compromise erase/insert logic and iteration boundary checks.

## Test/Build Signals
Signals are correct counts after insert/erase/join/split and `empty()` tracking the head sentinel’s empty representation.
