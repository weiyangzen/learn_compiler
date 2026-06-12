# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/pat_trie_/pat_trie_.hpp
## Purpose
Primary implementation header for PBDS Patricia tries (`pat_trie_map` and `pat_trie_set`). It defines the container, its node ownership model, iterator aliases, policy access, and the set of operations implemented by the companion `_fn_imps.hpp` files.

## Important APIs/Data Structures
The class inherits from synthetic access traits, node-update policy, `types_traits`, and `pat_trie_base`.
Persistent state includes the head sentinel `m_p_head`, leaf count `m_size`, and static allocators for head/internal/leaf nodes.
It defines nested RAII support (`cond_dealtor`) and `branch_bag` for split/join branch preallocation.
Public APIs cover construction, iteration, insert/erase/find, bounds, split/join, access-trait and node-update accessors, and map-style `operator[]` where enabled.

## Control Flow
The trie is prefix-compressed and stores either leaves with full values or internal nodes describing shared prefixes and branching indices. Most structural algorithms delegate into included implementation fragments: construction, iterator factories, insert/join, erase, find, info, policy access, split, debug, tracing, and node-update application. The head sentinel is central because it stores the root pointer and cached extrema for iteration.

## Dependencies
Depends on standard utilities, PBDS exception and policy headers, type/trait helpers, synthetic access traits, `pat_trie_base.hpp`, optional debug map support, and the family of `_fn_imps.hpp` files included at the end.

## Integration Points
Acts as the hub of the entire `pat_trie_` directory. `traits.hpp` plugs this class into PBDS trie dispatch, while user-defined access traits and node-update policies are embedded directly via inheritance.

## Risks
This container is structurally more complex than the ordered-vector and pairing-heap families because correctness depends on compressed-prefix invariants, head-sentinel caches, recursive merge/split logic, and policy updates over heterogeneous node kinds. The heavy use of inheritance and macro-expanded template signatures also makes maintenance brittle.

## Test/Build Signals
Successful compilation requires all companion implementation fragments to stay signature-compatible. Runtime signals include correct lexicographic iteration, exact and bound lookups over shared prefixes, and clean debug validation after insert/erase/join/split workloads.
