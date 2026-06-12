# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/thin_heap_/split_join_fn_imps.hpp

## Purpose
Implements split/join operations that restructure the container while preserving its invariants.

## Important APIs/Data Structures
Primary functions/methods:
- `split`
- `PB_DS_ASSERT_VALID`
- `if`
- `to_linked_list`
- `while`
- `_GLIBCXX_DEBUG_ASSERT`
- `make_root_and_link`
- `join`

## Control Flow
- `split` walks heap iterators and moves matching entries out one by one; there is no structural partition by key or rank.
- `join` concatenates root lists and updates `m_p_max`, relying on subsequent `pop` or `modify` operations to consolidate as needed.

## Dependencies
- The owning container depends heavily on adjacent detail headers in the same directory; this file is one partition inside a larger header-only implementation unit.

## Integration Points
Integrates with the left-child/next-sibling heap base, shared point iterators, and optional trace/debug facilities. Higher-level `pb_ds::priority_queue` dispatch selects this implementation when the thin-heap tag is used.

## Risks
- Split/join code is pointer-heavy and easy to break with off-by-one sentinel handling or stale metadata updates.
- Heap variants rely on nontrivial structural invariants across siblings, ranks, and root exposure; subtle bugs may only surface after long mutation sequences.

## Test/Build Signals
- Contains `_GLIBCXX_DEBUG` paths, so debug builds exercise extra invariant checks and are the clearest signal for structural regressions.
- This is template code with header-only definitions, so successful compilation of representative instantiations is itself an important build signal.
