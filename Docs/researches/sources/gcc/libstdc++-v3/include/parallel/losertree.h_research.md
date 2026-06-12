# Research: sources/gcc/libstdc++-v3/include/parallel/losertree.h

## Purpose
This header implements a family of loser-tree tournament structures used to accelerate k-way merging. It offers stable and unstable forms, guarded and unguarded forms, and variants that store full values or pointers to values.

## Important APIs/data structures
- Base/value trees:
  - `_LoserTreeBase`
  - `_LoserTree<stable, _Tp, _Compare>`
- Pointer-based trees:
  - `_LoserTreePointerBase`
  - `_LoserTreePointer<stable, _Tp, _Compare>`
- Unguarded value trees:
  - `_LoserTreeUnguardedBase`
  - `_LoserTreeUnguarded<stable, _Tp, _Compare>`
- Unguarded pointer trees:
  - `_LoserTreePointerUnguardedBase`
  - `_LoserTreePointerUnguarded<stable, _Tp, _Compare>`
- Common operations:
  - `__insert_start`
  - `__init_winner`
  - `__init`
  - `__delete_min_insert`
  - `__get_min_source`

## Control flow
- Constructors round sequence count up to the next power of two using `__rd_log2`.
- Initialization inserts one head per input sequence and recursively builds winners from the leaves upward.
- Each `__delete_min_insert` removes the current winner and replays comparisons from the corresponding leaf toward the root.
- Stable variants break equal-key ties by source index; unstable variants do not.
- Guarded variants explicitly track exhausted sources with `_M_sup`; unguarded variants require every sequence to stay non-empty or to carry sentinels.

## Dependencies
- `<bits/stl_algobase.h>`
- `<bits/stl_function.h>`
- `parallel/features.h`
- `parallel/base.h`

## Integration points
- `multiway_merge.h` selects among these tree families depending on stability requirements, sentinel availability, and whether pointer storage is preferable for the element type.
- The traits switch `_LoserTreeTraits` in `multiway_merge.h` is built around these implementations.

## Risks
- This file is template-dense and memory-management-heavy, with many manual constructions and destructor paths.
- Unguarded variants rely on strict sentinel preconditions; violating them breaks correctness immediately.
- Stable vs. unstable behavior changes tie semantics, so the correct variant must match public API expectations.

## Test/build signals
- Assertion builds check that dummy sources never win at the root.
- Real signal comes from merge-level correctness and stability tests, especially across equal keys and exhausted-sequence boundaries.
