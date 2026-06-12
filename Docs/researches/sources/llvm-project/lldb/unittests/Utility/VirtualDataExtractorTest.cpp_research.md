# Research: sources/llvm-project/lldb/unittests/Utility/VirtualDataExtractorTest.cpp

## Purpose
Exhaustively tests VirtualDataExtractor reads over one or more virtual address ranges, including endian handling, checked/unchecked accessors, arrays, strings, floats, LEB128, and subset extraction.

## Important APIs/Data Structures
VirtualDataExtractor, DataBufferHeap, DataBufferSP, GetData, GetU8/U16/U32/U64, GetAddress, unchecked variants, GetCStr, GetFloat/GetDouble, GetULEB128/GetSLEB128, GetU8Array/U16Array/U32Array/U64Array, GetMaxU64/GetMaxS64, GetByteSize, GetSharedDataExtractor.

## Control Flow
Tests create extractors over byte buffers mapped to virtual bases, read values while tracking virtual offsets, and verify invalid reads return zero/null without crossing entry boundaries. Later cases build multiple mappings and subsets to test non-contiguous and contiguous-region behavior.

## Dependencies
Depends on lldb/Utility/VirtualDataExtractor.h, DataBufferHeap, endian utilities, gtest, and C memory comparison helpers.

## Integration Points
VirtualDataExtractor is relevant to memory/object data views where bytes are addressed by virtual address rather than flat file offset; this protects debugger reads of sparse ranges.

## Risks
Boundary handling is subtle: reads must not span mapping entries, and invalid reads must leave offsets unchanged in some paths. Unchecked APIs assume callers have validated availability.

## Test/Build Signals
Large utility gtest suite with exact numeric, offset, null, and byte-size assertions across checked and unchecked read paths.
