# Research: sources/llvm-project/libcxx/include/__cxx03/__algorithm/sort_heap.h

## Purpose
`sort_heap.h` implements C++03 `std::sort_heap`, turning an existing heap range into sorted order by repeatedly popping the heap maximum to the end.

## Important APIs/Data Structures
The internal `__sort_heap<_AlgPolicy>` performs the loop over `__pop_heap`; public overloads are `sort_heap(first,last,comp)` and `sort_heap(first,last)`. It uses `__comp_ref_type` to hold comparator references and `_ClassicAlgPolicy` for the public algorithm policy.

## Control Flow
The algorithm saves the original end, computes the heap length, and repeatedly calls `__pop_heap` while shrinking the logical heap by one element. After the range is sorted, it checks strict weak ordering for the resulting range in enabled debug modes.

## Dependencies
It depends on comparator helpers, iterator operations, `pop_heap`, iterator traits, copy constructibility/assignability type traits, move utilities, and the strict weak ordering debug checker.

## Integration Points
This header is the heap-sorting finalization layer used by `<algorithm>` heap APIs. It shares heap behavior with `make_heap`, `push_heap`, and `pop_heap` through `_IterOps` and algorithm-policy dispatch.

## Risks
The input must already model a heap under the same comparator; otherwise the output is unspecified. Comparator violations may only be caught by debug checks, and the algorithm requires random-access iterators with assignable/copyable iterator objects.

## Test/Build Signals
Build signals are successful instantiation with random-access iterators. Test signals include sorted ascending output for default `less`, comparator-respecting output for custom comparisons, no work for empty/singleton ranges, and debug strict-ordering checks after sorting.
