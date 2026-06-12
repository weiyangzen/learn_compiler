# Research: sources/llvm-project/lldb/unittests/Utility/RangeTest.cpp

## Purpose
Tests the core `Range<Base, Size>` value type for construction, validity, mutation, containment, union/intersection predicates, ordering, and equality.

## Important APIs/Data Structures
Uses `Range<lldb::addr_t, uint32_t>` as `RangeT` and APIs `GetRangeBase`, `GetRangeEnd`, `GetByteSize`, `IsValid`, `Clear`, `SetRangeBase`, `SetRangeEnd`, `Slide`, `Contains`, `ContainsEndInclusive`, `Union`, `DoesAdjoinOrIntersect`, `DoesIntersect`, comparison operators, and type static assertions.

## Control Flow
Tests default and parameter constructors, zero-size invalidity, copying, clearing with and without a start address, base/end mutation, sliding, address/range containment, union of adjacent/intersecting/non-adjacent ranges, intersection/adjoin predicates, and ordering/equality including invalid zero-size ranges.

## Dependencies
Depends on `lldb/Utility/RangeMap.h`, LLDB address typedefs, `<type_traits>`, and GTest.

## Integration Points
`Range` is the primitive interval representation used by `RangeMap` and address/byte-size utilities.

## Risks
Several `FIXME` comments document likely unintended behavior for invalid ranges, including inclusive containment at zero and zero-size range containment.

## Test/Build Signals
Included in `UtilityTests`; failures show changed interval semantics or invalid-range ordering.
