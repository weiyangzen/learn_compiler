# Research: sources/llvm-project/lldb/include/lldb/Utility/DataExtractor.h

## Purpose
`DataExtractor` is LLDB's core read-only byte-view helper for decoding target data out of caller-owned memory or shared `DataBuffer` storage. It centralizes byte order, address-size, bounds checking, string extraction, integer extraction, LEB128 decoding, subset views, checksumming, and formatted dumps.

## Important APIs/Data Structures
The main type is `lldb_private::DataExtractor`, with `Type` dump-format tags for byte, integer, pointer, float, Unicode, and instruction-like display. Construction supports empty extractors, raw memory spans, shared buffers, and subranges of another extractor. Important APIs include `GetData`, `PeekData`, `GetCStr`, `GetU8/U16/U32/U64`, `GetMaxU32`, `GetMaxU64`, signed variants, bitfield extraction, `GetSLEB128`, `GetULEB128`, `GetSubsetExtractorSP`, `SetData`, `SetByteOrder`, `SetAddressByteSize`, `Append`, `Copy`, `Checksum`, and `GetAsLLVM`.

## Control Flow
Callers configure the byte order and address size at construction or via setters, then drive extraction with an `offset_ptr`. Safe getters validate the offset and advance it only when enough bytes exist; unchecked getters assume prior validation and only perform endian conversion. Subset APIs create bounded extractors sharing the original storage when possible. Dump and checksum paths iterate over the visible `[m_start, m_end)` range.

## Dependencies
This header depends on LLDB `DataBuffer`, endian definitions, core LLDB typedefs, and LLVM `ArrayRef`, `DataExtractor`, `DWARFDataExtractor`, and byte-swap utilities. It forward-declares `Log`, `Stream`, and `llvm::SmallVectorImpl`.

## Integration Points
It is the decoding substrate for debug info, registers, process memory, object files, and remote packets that expose bytes. `RegisterValue`, `Scalar`, streams, and DWARF-facing code can convert through it. `GetAsLLVM` bridges LLDB's extractor state to LLVM's extractor APIs.

## Risks
The largest risks are stale `offset_ptr` handling, unchecked getters used without bounds checks, mismatched byte order, incorrect address byte size, and lifetime errors when raw caller-owned data outlives the extractor. Appending or copying can also change ownership and contiguity assumptions.

## Test/Build Signals
Useful signals include LLDB utility/unit tests that exercise endian reads, truncated data, C strings, LEB128 values, bitfields, subset extraction, and conversion to LLVM extractors. A build failure here usually fans out broadly because many LLDB libraries include this header.
