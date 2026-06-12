# Research: sources/llvm-project/lldb/source/Utility/DataExtractor.cpp

## Purpose
`DataExtractor.cpp` implements LLDB's byte-reading utility for extracting integers, addresses, floating-point values, LEB128s, C strings, checksums, subranges, and formatted byte dumps from owned or externally owned data.

## Important APIs/data structures
The main type is `DataExtractor`, with `m_start`, `m_end`, `m_byte_order`, `m_addr_size`, and optional `m_data_sp` ownership. Key APIs include constructors, `SetData`, `Clear`, `GetSharedDataOffset`, `GetU8/U16/U32/U64`, unchecked variants, `GetMaxU64`, `GetMaxS64`, bitfield helpers, `GetFloat`, `GetDouble`, `GetLongDouble`, `GetAddress`, `ExtractBytes`, `CopyData`, `CopyByteOrderedData`, `GetCStr`, `PeekCStr`, `GetULEB128`, `GetSLEB128`, `Skip_LEB128`, `PutToLog`, `Copy`, `Append`, `Checksum`, and `GetSubsetExtractorSP`.

## Control flow
Data can be attached by raw pointer or shared `DataBuffer`. Reads use offset pointers and bounds checks, returning zero/null on failure while preserving offsets where documented. Endian-sensitive paths use local unaligned `memcpy` helpers and byte swapping. Subrange setup caps requested lengths to available data and retains shared buffer ownership when possible. Append creates a new heap buffer containing both byte ranges.

## Dependencies
The file depends on `DataExtractor.h`, `DataBuffer.h`, `DataBufferHeap.h`, `LLDBAssert.h`, `Log.h`, `Stream`, `StreamString`, `UUID`, LLVM LEB128, MD5, math extras, and array/string helpers.

## Integration points
Object parsers, DWARF readers, packet decoders, memory readers, register decoding, and diagnostics use `DataExtractor` as the common bounded binary reader. `DataEncoder` and `DataBuffer*` are natural companion utilities.

## Risks
Raw-pointer extractors do not own data, so lifetime must outlive the extractor. Unchecked reads require proven bounds. Many failure paths return zero, which can be ambiguous with valid zero values unless callers check offsets or validity. Endian/address-size settings must match the target data or decoded values will be wrong.

## Test/build signals
`DataExtractor.cpp` is built into `lldbUtility`. Strong tests cover endian conversion, offset preservation on failure, variable-width reads, bitfields, LEB128 bounds, C-string termination, subextractors, append behavior, checksums, and long-double platform differences.
