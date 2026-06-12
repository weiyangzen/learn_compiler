# Research: sources/gcc/libstdc++-v3/include/bits/stl_heap.h

## Purpose
This header implements libstdc++'s heap algorithms behind `<queue>` and the standard heap utilities. It provides the internal sift-up, sift-down, heap-construction, and heap-checking primitives plus the public `push_heap`, `pop_heap`, `make_heap`, `sort_heap`, `is_heap`, and `is_heap_until` APIs. The implementation is generic over random-access iterators and comparator types, while layering debug and concept checks around the algorithm core.

## Important APIs/Data Structures
- Heap validation helpers:
  - `__is_heap_until(__first, __n, __comp)`
  - `__is_heap(__first, __n)` and comparator overloads
- Core internal mutators:
  - `__push_heap`
  - `__adjust_heap`
  - `__pop_heap`
  - `__make_heap`
  - `__sort_heap`
- Public APIs:
  - `push_heap`
  - `pop_heap`
  - `make_heap`
  - `sort_heap`
  - `is_heap_until`
  - `is_heap`
- Data handled internally:
  - parent/child indices encoded with iterator `difference_type`
  - temporary `_ValueType` copies/moves used during reheapification
  - comparator adapters such as `__gnu_cxx::__ops::less`

## Control Flow
1. Heap validation starts with `__is_heap_until`, which walks children from index `1`, checks each child against its computed parent, and returns the first violating index or `n` if the range is a heap.
2. `push_heap` moves the last element into a temporary and calls `__push_heap`, which repeatedly compares the temporary against its parent and bubbles it upward until the heap property is restored.
3. `pop_heap` decrements `last`, swaps the root with the old tail through `__pop_heap`, then calls `__adjust_heap` to push the displaced root value downward and finally back upward if needed.
4. `make_heap` starts at the last internal parent `(__len - 2) / 2` and repeatedly calls `__adjust_heap` while walking backward to the root, producing a heap bottom-up.
5. `sort_heap` repeatedly shrinks the heap by one element and uses `__pop_heap` to place the current maximum at the end.
6. Public validation APIs reuse `std::distance` from the iterator utilities to convert `[first, last)` into the index-based internal routines.

## Dependencies
- Direct includes:
  - `<debug/debug.h>` for debug-mode range and heap assertions
  - `<bits/move.h>` for move-based element shuffling
  - `<bits/predefined_ops.h>` for comparator wrappers such as `__ops::less`
  - `<bits/stl_iterator_base_funcs.h>` for `std::distance`
- Type extraction through `iterator_traits` and concept-style requirement macros from libstdc++'s older checking framework

## Integration Points
- `std::priority_queue` and user code calling `<algorithm>` heap functions ultimately rely on these implementations.
- The file depends on iterator metadata from `stl_iterator_base_types.h` and iterator distance helpers from `stl_iterator_base_funcs.h`.
- Debug-mode validation macros tie these algorithms into libstdc++'s checked-iterator infrastructure.
- Comparator wrappers align heap ordering with the same predefined-ops machinery used by other algorithms.

## Risks
- The algorithms assume valid random-access iterators and correct comparator semantics; violations can silently corrupt ordering outside debug builds.
- `__adjust_heap` and `__push_heap` are index-heavy and sensitive to off-by-one errors, especially around even-length heaps and the single-left-child case.
- Public APIs copy or move element values through temporaries; unusual value types with expensive or throwing moves can affect behavior and performance.
- Comparator misuse is particularly dangerous because the implementation assumes an irreflexive strict weak ordering when checking and restoring the heap property.

## Test/Build Signals
- The presence of `__glibcxx_function_requires` and `__glibcxx_requires_*` macros shows this file is exercised in both normal and debug-checked library builds.
- `constexpr` annotations up to `_GLIBCXX20_CONSTEXPR` indicate conformance pressure from modern compile-time algorithm tests.
- `is_heap`/`is_heap_until` reuse `std::distance`, so iterator-category regressions in the base iterator headers would surface here during library algorithm testing.
