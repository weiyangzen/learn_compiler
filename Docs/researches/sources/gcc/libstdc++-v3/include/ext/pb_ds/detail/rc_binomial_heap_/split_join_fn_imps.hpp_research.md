# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/rc_binomial_heap_/split_join_fn_imps.hpp

## Purpose
Implements split/join operations that restructure the container while preserving its invariants.

## Important APIs/Data Structures
Primary functions/methods:
- `split`
- `PB_DS_ASSERT_VALID`
- `make_binomial_heap`
- `find_max`
- `join`

## Control Flow
- `split` iterates through heap elements, moving predicate-matching nodes into `other`, so it is implemented as repeated logical extraction rather than a structural partition by key.
- `join` first canonicalizes both heaps into ordinary binomial heaps, then delegates to the base join logic and clears the redundant counter state.

## Dependencies
- The owning container depends heavily on adjacent detail headers in the same directory; this file is one partition inside a larger header-only implementation unit.

## Integration Points
Integrates with `binomial_heap_base_` for core node allocation and heap semantics, while the redundant counter adds a lazier consolidation layer. Public `priority_queue` instantiations reach these templates through pb_ds heap dispatch code rather than calling them directly.

## Risks
- Split/join code is pointer-heavy and easy to break with off-by-one sentinel handling or stale metadata updates.
- Heap variants rely on nontrivial structural invariants across siblings, ranks, and root exposure; subtle bugs may only surface after long mutation sequences.

## Test/Build Signals
- This is template code with header-only definitions, so successful compilation of representative instantiations is itself an important build signal.
