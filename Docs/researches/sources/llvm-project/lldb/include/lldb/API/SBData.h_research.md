# Research: sources/llvm-project/lldb/include/lldb/API/SBData.h

## Purpose
`SBData` is the public byte-buffer/data-extractor API for LLDB. It allows clients and formatters to read typed values from raw bytes and create data blocks for synthetic values or memory operations.

## Important APIs and Data Structures
Important methods include byte order/address-size accessors, validity, byte size, typed getters for floats, doubles, addresses, signed/unsigned integers, strings, raw data reads, descriptions, `SetData`, `SetDataWithOwnership`, `Append`, static create-from-array/string helpers, and mutating set-from-array/string helpers. Storage is `DataExtractorSP`.

## Control Flow
Clients create or receive `SBData`, set byte order and address size, then read typed values at offsets using `SBError` for diagnostics. Data can be assembled from arrays or appended to build larger buffers.

## Dependencies
The header includes `SBDefines.h` and references `SBError`, `SBStream`, byte order enums, offsets, and private `DataExtractor`.

## Integration Points
`SBData` is used by values, processes, sections, instructions, targets, and synthetic providers. It is especially important for Python formatters that create `SBValue` objects from raw data.

## Risks
Endianness, address byte size, and offset bounds determine correctness. Some signatures preserve parameter names for SWIG typemaps, making refactors risky. Ownership-taking APIs require clear buffer lifetime expectations.

## Test/Build Signals
Tests should read every typed accessor with valid and invalid offsets, verify endian handling, append data, create from arrays, and validate SWIG typemap behavior. Header compile is a core signal.
