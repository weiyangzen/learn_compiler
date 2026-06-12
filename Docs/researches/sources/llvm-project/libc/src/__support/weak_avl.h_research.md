# Research: sources/llvm-project/libc/src/__support/weak_avl.h

## Purpose
Provides a header-only weak AVL tree node template used as a stable-address ordered container building block inside libc support code.

## Important APIs/Data Structures
- Types/enums/classes: `WeakAVLNode`, `FixupSite`, `WalkType`.
- The central type is `WeakAVLNode<T>` with parent/child pointers, two rank-difference flags, `OptionalNodePtr`, `FixupSite`, and `WalkType`. Public static APIs include `find`, `find_or_insert`, `erase`, `destroy`, `rotate`, and `walk`.

## Control Flow
Lookup walks left or right using a ternary comparator. Insertion allocates a node, links it under the discovered parent, then promotes, toggles rank flags, and performs single or double rotations. Erase unlinks leaf/one-child/two-child cases, deletes the stable node, then demotes or rotates to restore WAVL rank invariants.

## Dependencies
- Includes: `hdr/stdint_proxy.h`, `src/__support/CPP/bit.h`, `src/__support/CPP/new.h`, `src/__support/CPP/optional.h`, `src/__support/CPP/utility/move.h`, `src/__support/alloc-checker.h`, `src/__support/libc_assert.h`, `src/__support/macros/attributes.h`, `src/__support/macros/config.h`.
- Notable helper references: `LIBC_NAMESPACE_DECL`, `cpp::move`, `cpp::nullopt`, `cpp::optional`.

## Integration Points
This integrates wherever libc needs an intrusive-like tree with stable node pointers and caller-provided comparison/finalization behavior.

## Risks
- Comparator consistency is critical; inconsistent ordering can corrupt search-tree placement. Rank-difference flag updates are subtle, so insertion/deletion changes need invariant-heavy tests including rotations and two-child deletion.

## Test/Build Signals
- Build signal is successful inclusion by the matching implementation and public header generation without duplicate or mismatched declarations.
- Runtime signal should come from libc unit tests or integration tests for the corresponding public API, especially boundary/error cases noted above.
