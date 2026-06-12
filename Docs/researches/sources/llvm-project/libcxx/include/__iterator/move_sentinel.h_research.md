# Research: sources/llvm-project/libcxx/include/__iterator/move_sentinel.h

## Purpose
Implements C++20 `std::move_sentinel`, the sentinel companion for `move_iterator`.

## Important APIs/Data Structures
Defines `move_sentinel<Sent>`, constructors/conversions, `base`, and comparison/distance operators between `move_iterator` and `move_sentinel`.

## Control Flow
The sentinel stores the underlying sentinel and comparisons/differences unwrap the move iterator base before comparing or subtracting.

## Dependencies
Uses move_iterator, sentinel concepts, convertibility/assignability traits, and move support. Observed includes in this header: `__concepts/assignable.h`, `__concepts/convertible_to.h`, `__concepts/semiregular.h`, `__config`, `__utility/move.h`, `__undef_macros`. Feature/availability gates observed: C++20.

## Integration Points
Allows ranges with move iterators and distinct sentinels to preserve sentinel behavior.

## Risks
Base conversion constraints must prevent invalid sentinel conversions while allowing const/non-const compatible sentinels. Distance sign must match sized-sentinel rules.

## Test/Build Signals
Cover construction, conversion/assignment, equality with move_iterator, sized-sentinel subtraction both directions, and invalid conversion compile failures.
