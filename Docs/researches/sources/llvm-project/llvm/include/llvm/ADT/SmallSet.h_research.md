# Research: sources/llvm-project/llvm/include/llvm/ADT/SmallSet.h

Source group: `group-006154-8c6923bab579`
Grouped report: `Docs/researches/groups/group-006154-8c6923bab579_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/SmallSet.h`
Purpose: generic “small then tree” set wrapper. It stores elements in a `SmallVector<T, N>` with linear search until capacity is exceeded, then promotes permanently to `std::set<T, C>`; pointer specializations bypass this and inherit from `SmallPtrSet`.

Dependencies and integration: it uses `ADL`, `STLForwardCompat`, `SmallPtrSet`, `SmallVector`, and iterator facade support, with `SmallSetIterator` abstracting over either vector or set iterators through a tagged union. Risks/study notes: iteration order changes across promotion boundaries (insertion order while small, comparator order when large), there is no shrink-back path, and performance is intentionally biased toward tiny sets with `N <= 32`.
