# Research: sources/llvm-project/libcxx/include/__cxx03/__algorithm/unique.h

## Purpose
`unique.h` implements C++03 `std::unique`, removing consecutive equivalent elements in place and returning the new logical end.

## Important APIs/Data Structures
Internal `__unique<_AlgPolicy>` returns a pair of the new end and consumed end. Public overloads are `unique(first,last,pred)` and `unique(first,last)` using `__equal_to`.

## Control Flow
The implementation first uses `__adjacent_find` to locate the first duplicate run. It then scans ahead, moving each non-equivalent element into the next kept slot via policy-aware `__iter_move`, advances the kept frontier, and returns the new logical end.

## Dependencies
It depends on `adjacent_find`, comparator helpers, iterator operations, iterator traits, move utilities, and `pair`.

## Integration Points
The algorithm is exposed through `<algorithm>` and shares `_ClassicAlgPolicy` with the rest of libc++. It composes with erase-remove idioms in containers that erase the trailing unspecified range.

## Risks
Only consecutive duplicates are removed; callers must sort or group first if global uniqueness is desired. Predicate equivalence must be consistent across adjacent comparisons, and moved-from tail elements remain valid but unspecified.

## Test/Build Signals
Build signals include forward-iterator instantiation. Test signals include correct new end, preservation of first element in each run, no moves before the first duplicate, custom predicate behavior, and empty/singleton range handling.
