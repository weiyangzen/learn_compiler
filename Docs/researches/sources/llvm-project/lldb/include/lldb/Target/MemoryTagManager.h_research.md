# Research: sources/llvm-project/lldb/include/lldb/Target/MemoryTagManager.h

## Purpose
`MemoryTagManager.h` declares an architecture-neutral interface for memory tagging. It lets higher-level LLDB commands manipulate logical pointer tags, allocation tags, granules, tagged ranges, transport packing, core-file tag extraction, and tag repetition.

## Important APIs/Data Structures
`MemoryTagManager::TagRange` is a `Range<lldb::addr_t, lldb::addr_t>`. Core APIs include `GetLogicalTag`, `RemoveTagBits`, `AddressDiff`, `GetGranuleSize`, `ExpandToGranule`, `MakeTaggedRange`, `MakeTaggedRanges`, `GetAllocationTagType`, `GetTagSizeInBytes`, `UnpackTagsData`, `UnpackTagsFromCoreFileSegment`, `PackTags`, and `RepeatTagsForRange`. `CoreReaderFn` abstracts reading compressed tags from a core-file segment.

## Control Flow
Command or protocol code removes logical tag bits, aligns ranges to granules, validates region coverage, reads packed tag data, unpacks it into per-granule tag values, and optionally repeats/repacks tags for writes or server responses. Sparse operations use `MakeTaggedRanges`.

## Dependencies
The header depends on `MemoryRegionInfo`, `RangeMap`, LLDB private declarations, and `llvm::Error`/`Expected`.

## Integration Points
This interface connects memory commands, remote GDB `qMemTags`/`QMemTags` packets, core-file readers, architecture-specific tag implementations such as MTE, and memory-region tagging metadata.

## Risks
Range validation must ignore logical tag bits while preserving correct address ordering. Granule alignment can expand the requested range. Transport tag sizes may differ from logical tag widths. Core-file unpacking assumes aligned inputs and sufficient segment data.

## Test/Build Signals
Tests should cover logical tag extraction/removal, address diff with tagged pointers, range expansion, tagged-region validation, sparse range selection, pack/unpack validation, core segment bounds errors, and tag repetition edge cases.
