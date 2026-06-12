# Research: sources/llvm-project/lldb/source/Target/CoreFileMemoryRanges.cpp

## Purpose
Finalizes memory ranges selected for core-file saving by sorting, merging compatible overlaps, and rejecting ambiguous overlapping permissions.

## Important APIs/data structures
Works on `CoreFileMemoryRanges`, whose entries contain an address range and LLDB permissions. Helpers classify overlaps, edge intersections, and permission equality.

## Control flow
`FinalizeCoreFileSaveRanges` sorts ranges, walks backward from the end, and compares adjacent entries. Overlapping ranges with equal permissions are merged. Permission-mismatched ranges are allowed only when they merely touch/intersect at a boundary; true overlaps return an error. Successful merges update both the entry range fields and embedded `CoreFileMemoryRange` data before erasing the redundant entry.

## Dependencies
Uses LLDB `Status`, address-range utilities, and permission data carried by `CoreFileMemoryRange`.

## Integration points
Called by core-file creation paths after target/process code calculates ranges to save.

## Risks
The loop assumes the range list is non-empty; callers must avoid empty-list underflow. The implementation assumes overlapping ranges with matching permissions can be coalesced safely and mismatched true overlaps are unrecoverable.

## Test/build signals
Signals include core-file save tests with adjacent, overlapping, and permission-mismatched mappings, plus error-message checks for invalid overlap calculations.
