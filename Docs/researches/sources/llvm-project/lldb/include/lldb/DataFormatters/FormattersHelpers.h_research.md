# Research: sources/llvm-project/lldb/include/lldb/DataFormatters/FormattersHelpers.h

## Purpose
Collects helper utilities shared by hardcoded data formatters.

## Important APIs/Data Structures
Functions include address/pointer extraction helpers such as `GetArrayAddressOrPointerValue` and platform constants such as `GetOSXEpoch`. `InferiorSizedWord` represents a target-sized word with pointer byte size, max construction from a process, bit/byte size accessors, integer value access, and `DataExtractor` conversion.

## Control Flow
Formatters call these helpers while interpreting `ValueObject` memory or producing target-sized scalar values. `InferiorSizedWord` adapts behavior to the process address-byte-size.

## Dependencies
Uses `ValueObject`, `Process`, `Address`, `DataExtractor`, byte order enums, and target pointer-size information.

## Integration Points
Hardcoded standard-library and language formatters use these helpers for pointer arithmetic, memory reads, and epoch/time conversions.

## Risks
Pointer-size assumptions must match the inferior process. Endianness and invalid pointer values can produce misleading display.

## Test/Build Signals
Tests should cover 32-bit and 64-bit processes, endian conversion, null/invalid array addresses, and date/time formatter helpers.
