# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/pat_trie_/iterators_fn_imps.hpp
## Purpose
Implements forward, reverse, and node-iterator entry points for the Patricia trie.

## Important APIs/Data Structures
`begin`/`end` are built from the head sentinel’s cached minimum leaf and the head node itself.
`rbegin`/`rend` derive reverse traversal from `end()`.
`node_begin` returns an iterator rooted at `m_p_head->m_p_parent`; `node_end` is the null node sentinel.
The head sentinel stores the iteration anchors `m_p_min` and `m_p_max`.

## Control Flow
All functions are constant-time factories. Empty-state handling is concentrated in `rbegin`, which returns `rend()` instead of decrementing `end()` when there are no keys.

## Dependencies
Depends on iterator types defined through `pat_trie_base.hpp` and on head-sentinel cache maintenance performed by insert/erase/split/join paths.

## Integration Points
Public iteration over trie keys and policy-level node traversal both start here. Debug validation also uses these accessors to prove that cached min/max pointers remain correct.

## Risks
Iterator correctness is only as good as the head sentinel caches. If a mutation path forgets to update `m_p_min` or `m_p_max`, forward or reverse iteration fails immediately.

## Test/Build Signals
Signals are correct begin/end behavior on empty and non-empty tries, stable reverse traversal, and node iteration reaching the root subtree after copy/join/split.
