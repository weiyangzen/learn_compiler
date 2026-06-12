# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/MemoryTagManagerAArch64MTE.cpp

## Purpose
`MemoryTagManagerAArch64MTE.cpp` implements AArch64 Memory Tagging Extension behavior for LLDB. It understands logical tag bits, granule alignment, tag packing, core-file tag decoding, and tagged-region filtering.

## Important APIs/data structures
Key APIs include `GetLogicalTag`, `RemoveTagBits`, `AddressDiff`, `GetGranuleSize`, `GetAllocationTagType`, `GetTagSizeInBytes`, `ExpandToGranule`, `MakeTaggedRange`, `MakeTaggedRanges`, `UnpackTagsData`, `UnpackTagsFromCoreFileSegment`, `PackTags`, and `RepeatTagsForRange`.

## Control flow
Address operations strip the top byte and use a fixed 16-byte granule. Range creation validates non-inverted ranges, expands to granules, and verifies memory regions are tagged. Core-file unpacking aligns to two granules because core tag data stores two 4-bit tags per byte.

## Dependencies
It depends on `MemoryTagManagerAArch64MTE.h`, `MemoryRegionInfo`, `llvm::Expected`, `llvm::Error`, and assertions.

## Integration points
LLDB memory read/write commands and core-file readers use this manager when displaying or modifying AArch64 MTE allocation tags.

## Risks
Incorrect granule alignment or tag stripping can address the wrong memory. Region lists must be sorted and non-overlapping for `MakeTaggedRanges` assumptions to hold.

## Test/build signals
MTE tests should cover tagged and untagged regions, top-byte stripping, invalid tag values, packed core-file nibbles, repeated tag patterns, and boundary-aligned ranges.
