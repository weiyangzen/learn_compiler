# Research: sources/llvm-project/llvm/include/llvm/ADT/SmallPtrSet.h

Source group: `group-006154-8c6923bab579`
Grouped report: `Docs/researches/groups/group-006154-8c6923bab579_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/SmallPtrSet.h`
Purpose: pointer-specialized set optimized for “usually small” workloads. It has two representations: small-mode as an inline unsorted pointer array with linear lookup, and large-mode as a linear-probed hash table with an empty-marker sentinel and deletion implemented by back-shifting (`eraseFromBucket`) rather than tombstones.

Dependencies and integration: it depends on `EpochTracker` for iterator invalidation checking, `STLForwardCompat`, `iterator_range`, `MathExtras`, reverse-iteration support, and pointer-like traits; `SmallPtrSetImplBase` contains storage/rehash logic while `SmallPtrSetImpl` provides the typed interface. Risks/study notes: mutation invalidates iterators, `remove_if` in big mode intentionally uses mark-then-rebuild instead of repeated hole-closing erases, and the container is only appropriate for pointer-like payloads because it relies on special pointer encodings and `PointerLikeTypeTraits`.
