# Research: sources/llvm-project/lldb/unittests/Process/Utility/MemoryTagManagerAArch64MTETest.cpp

## Purpose
This file tests AArch64 MTE memory tag utilities: packing/unpacking tags, reading tags from core segments, address tag extraction/removal, granule alignment, tagged range construction, and tag repetition.

## Important APIs and Data Structures
Key APIs are `MemoryTagManagerAArch64MTE::UnpackTagsData`, `PackTags`, `UnpackTagsFromCoreFileSegment`, `GetLogicalTag`, `ExpandToGranule`, `MakeTaggedRange`, `MakeTaggedRanges`, `RemoveTagBits`, `AddressDiff`, and `RepeatTagsForRange`. Data structures include `MemoryTagManager::TagRange`, `MemoryRegionInfo`, and `MemoryRegionInfos`.

## Control Flow
Tests construct managers and inputs, assert success or exact LLVM error messages, and compare returned vectors/ranges. A local core reader lambda simulates compressed two-tags-per-byte core-file tag data. `MakeRegionInfo` builds tagged/untagged memory regions for range validation.

## Dependencies
Dependencies include process utility MTE support, LLDB memory region abstractions, LLVM error matchers, and GoogleTest/GoogleMock.

## Integration Points
The tests validate MTE behavior used by memory read/write tag commands, core-file tag extraction, and region-aware tag operations.

## Risks
Exact error-message checks are brittle. `MakeTaggedRanges` assumes ascending input regions, and tests document but do not enforce unsorted behavior.

## Test/Build Signals
Passing signals correct tag bounds checking, 16-byte granule math, top-byte tag handling, core-segment trimming, tagged-region validation, and repeating/truncating tag patterns.
