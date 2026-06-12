# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/pat_trie_/find_fn_imps.hpp
## Purpose
Implements lookup and ordered search operations for the Patricia trie, plus helpers for deriving prefixes and extremal descendants.

## Important APIs/Data Structures
`find` and const `find` return leaf iterators only for exact key matches.
`find_imp` descends through internal nodes via `get_child_node` and may stop at either a leaf or the deepest unmatched internal node.
`lower_bound_imp` uses `get_lower_bound_child_node` and a `checked_ind` prefix counter to find the first key not less than the query.
`upper_bound` layers on top of `lower_bound`.
`pref_begin`/`pref_end` abstract prefix iterators for leaves versus internal nodes.
`leftmost_descendant` and `rightmost_descendant` recover boundary leaves of a subtree.

## Control Flow
Exact lookup descends until a leaf or dead branch is reached, then compares the candidate leaf key for equality. Lower-bound search is more nuanced: it maintains how much of the prefix has already been checked and asks each internal node which child can still contain the first not-less-than key. If descent ends at a leaf smaller than the query, it advances to the next iterator position.

## Dependencies
Depends heavily on `synth_access_traits` for lexicographic comparisons and on internal-node navigation methods from `pat_trie_base.hpp`.

## Integration Points
These search routines are used by insertion, erasure, split preparation, debug validation, and all public associative queries exposed by `pat_trie_.hpp`.

## Risks
Correctness depends on prefix-compression invariants and on `get_lower_bound_child_node` making lexicographically consistent choices. Any mismatch between synthetic key comparison and trie branching would break ordered queries while exact key comparison might still appear to work.

## Test/Build Signals
Useful signals are exact hit/miss behavior, correct lower/upper bounds around compressed prefixes and prefix-related near misses, and stable leftmost/rightmost descendant results after structural mutations.
