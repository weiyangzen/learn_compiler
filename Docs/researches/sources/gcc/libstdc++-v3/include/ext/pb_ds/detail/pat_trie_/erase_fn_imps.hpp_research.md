# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/pat_trie_/erase_fn_imps.hpp
## Purpose
Implements key, iterator, reverse-iterator, predicate, and full-clear erasure for the Patricia trie, including structural compression after leaf removal.

## Important APIs/Data Structures
`erase(key)` resolves the candidate node with `find_imp`, confirms exact key equality, and removes the leaf.
`erase_leaf` and `actual_erase_leaf` delete a leaf and adjust `m_size` plus debug membership.
`erase_fixup` compresses internal nodes that become unary after a deletion and replays prefix and metadata updates up to the root.
`clear`/`clear_imp` recursively destroy the whole trie.
`update_min_max_for_erased_leaf` maintains the head sentinel’s minimum and maximum leaf caches.

## Control Flow
Key-based erase finds the deepest matching branch, verifies that it terminates at an equal leaf, then removes that leaf. `erase_fixup` is the subtle part: if an internal node is left with only one child, it is spliced out so the Patricia trie remains path-compressed. Otherwise it updates prefixes, reapplies node-update policy metadata, and climbs toward the root. Predicate erasure is implemented by repeated iterator erasure, prioritizing correctness over a specialized bulk algorithm.

## Dependencies
Depends on `find_imp`, node iterators, internal-node child manipulation from `pat_trie_base.hpp`, node-update callbacks, and debug map bookkeeping.

## Integration Points
This file is the destructive counterpart to `insert_join_fn_imps.hpp`. Iteration code depends on its maintenance of `m_p_head->m_p_min` and `m_p_head->m_p_max`, while policy clients depend on the update propagation.

## Risks
Deletion logic has to preserve both compressed-prefix correctness and head-sentinel caches. Unary-node compression is especially delicate because it changes parent/child relationships after the leaf is already gone. Iterator-based `erase_if` can also be expensive on large tries.

## Test/Build Signals
Signals include correct behavior when deleting the only key, deleting boundary keys, deleting keys that cause internal-node collapse, and repeated predicate erasure under `_GLIBCXX_DEBUG` without invariant failures.
