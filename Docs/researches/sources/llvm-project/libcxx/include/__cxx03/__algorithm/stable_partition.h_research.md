# Research: sources/llvm-project/libcxx/include/__cxx03/__algorithm/stable_partition.h

## Purpose
`stable_partition.h` implements C++03 `std::stable_partition`, preserving relative order while moving predicate-satisfying elements before predicate-failing elements.

## Important APIs/Data Structures
Core APIs are the forward-iterator and bidirectional-iterator overload sets of `__stable_partition_impl`, the dispatcher `__stable_partition`, and public `stable_partition(first,last,pred)`. The implementation uses temporary-buffer ownership pairs and returns the partition point.

## Control Flow
The public function dispatches by iterator category. Forward iterators recursively partition halves and rotate results together when buffering is unavailable, while bidirectional iterators can scan from both ends and use a temporary buffer when the segment fits. Constructed temporary elements are tracked by `__destruct_n` so partial construction is cleaned up on exceptions.

## Dependencies
It depends on iterator operations, `rotate`, iterator `advance`/`distance`, iterator traits, temporary buffer allocation, `unique_ptr`, destruction helpers, placement new, move utilities, and `pair`.

## Integration Points
The header is exposed through `<algorithm>` and shares libc++'s algorithm-policy abstraction. It integrates with the memory subsystem through `get_temporary_buffer` and with rotate-based algorithms to preserve stable ordering when no buffer is available.

## Risks
The algorithm must balance stability, exception safety, and temporary buffer lifetimes. Predicate exceptions or value move/construct failures can leave partially processed ranges, so destruction bookkeeping is critical. Recursion depth and repeated rotations can be costly without a buffer.

## Test/Build Signals
Build signals include instantiation for forward and bidirectional iterator categories. Test signals include stable ordering across true/false groups, correct returned partition point, exception-safety coverage for throwing predicates or moves, and operation on empty/all-true/all-false ranges.
