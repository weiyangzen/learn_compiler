# Research: sources/gcc/libstdc++-v3/include/parallel/merge.h

## Purpose
This header implements bounded merge primitives and a two-range parallel merge adapter. It exists mainly to support multiway-merge-based parallel merging while still offering efficient sequential fallback for small or incompatible cases.

## Important APIs/data structures
- `__merge_advance_usual`
- `__merge_advance_movc`
- `__merge_advance`
- `__parallel_merge_advance` overload for mixed iterator types: sequential fallback
- `__parallel_merge_advance` overload for same iterator type: forwards to `parallel_multiway_merge`
- Temporary two-sequence array: `_IteratorPair __seqs[2]`

## Control flow
- The sequential helpers merge at most `__max_length` elements and advance input iterators accordingly.
- `__merge_advance_movc` is structured to encourage conditional-move code generation rather than branch-heavy merging.
- The public `__merge_advance` currently always selects the movc variant.
- The same-type parallel overload builds a two-sequence descriptor array and delegates to exact-splitting `parallel_multiway_merge`.

## Dependencies
- `parallel/basic_iterator.h`
- `<bits/stl_algo.h>`
- Indirect dependency on `parallel_multiway_merge` and exact splitting from `multiway_merge.h`

## Integration points
- Used by `multiway_merge.h` as the two-sequence special case inside `__sequential_multiway_merge`.
- Provides a bridge from classic two-way merge semantics into the more general multiway merge engine.

## Risks
- The parallel path is only available when both input sequences use the same iterator type.
- Correctness depends on inputs already being sorted with respect to `__comp`.
- Bounded merge semantics advance iterators without necessarily exhausting them, so misuse by callers can cause subtle state bugs.

## Test/build signals
- Assertion builds check nonnegative merge length in the movc helper.
- Algorithm-level merge tests should cover partial merges and both same-type and mixed-type iterator cases.
