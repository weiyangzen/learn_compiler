# Research: sources/llvm-project/lldb/unittests/Utility/RangeMapTest.cpp

## Purpose
Tests `RangeVector` and `RangeDataVector` sorting, overlap calculation, lookup, custom sorting, and combining adjacent ranges.

## Important APIs/Data Structures
Uses `RangeVector<Base, Size>`, `RangeDataVector<Base, Size, Data>`, entry types, `Append`, `Sort`, `CombineConsecutiveRanges`, `GetOverlaps`, `FindEntryThatContains`, `FindEntryIndexesThatContain`, `CombineConsecutiveEntriesWithEqualData`, and GMock matchers.

## Control Flow
Tests signed bases, range union/intersection, combining adjacent ranges, overlap extraction across many shapes, lookup of non-overlapping and overlapping ranges, default and custom data sort order, and adjacent equal-data coalescing.

## Dependencies
Depends on `lldb/Utility/RangeMap.h`, GMock, and GTest.

## Integration Points
Range maps are used for address ranges, debug info, line tables, section extents, and other interval-indexed data.

## Risks
A TODO documents that `FindEntryThatContains` can miss an overlapping enclosing range for some addresses. Overlap-aware index lookup has different semantics and returns all matching data values.

## Test/Build Signals
Part of `UtilityTests`; failures indicate range ordering, overlap math, custom sort, or coalescing behavior changed.
