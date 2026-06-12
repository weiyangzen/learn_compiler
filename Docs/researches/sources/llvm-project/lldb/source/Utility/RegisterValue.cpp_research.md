# Research: sources/llvm-project/lldb/source/Utility/RegisterValue.cpp

## Purpose
Implements storage, conversion, parsing, comparison, and bit mutation for LLDB register values. It supports scalar integer/floating-point values and byte-vector registers while preserving byte order for memory interchange.

## Important APIs/Data Structures
`RegisterValue` switches on internal `Type` values such as invalid, unsigned widths, arbitrary-width integer, float/double/long double, and bytes. Core APIs include `SetValueFromData`, `SetValueFromString`, `GetAsMemoryData`, `SetFromMemoryData`, `GetScalarValue`, typed `GetAs*` accessors, `SetUInt`, `SetBytes`, `CopyValue`, equality, `SetBit`, and `ClearBit`.

## Control Flow
Data-setting validates source size and register byte size, caps extra bytes, and chooses parsing based on `RegisterInfo::encoding`. Integer encodings become scalar values, large integers use `APInt`, IEEE encodings become scalar floats, and vector encodings copy byte data. String parsing validates numeric ranges for signed/unsigned values and parses vector strings as byte lists inside braces.

## Dependencies
Uses `DataExtractor` for endian-aware byte copying, `Scalar` for numeric storage, `Status` for errors, `RegisterInfo` encoding/size metadata, and LLVM `APInt` helpers.

## Integration Points
Register contexts use this file to convert between remote register packets, memory writes, expression values, and typed LLDB register data. Error messages name the register through `RegisterInfo`.

## Risks
Byte-vector typed getters use reinterpret casts and host layout assumptions. Vector string parsing always calls `SetBytes` with little-endian order. Partial data behavior depends on the caller's `partial_data_ok` choice. Arbitrary-width integer behavior depends on correct native-endian extraction.

## Test/Build Signals
Tests should cover integer sizes 1/2/4/8/>8, endian conversion, partial reads, vector string parsing, signed range rejection, float parsing, bit operations for scalar and byte values, invalid encodings, and memory copy failures.
