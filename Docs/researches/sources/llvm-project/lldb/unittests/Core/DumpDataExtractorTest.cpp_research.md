# Research: sources/llvm-project/lldb/unittests/Core/DumpDataExtractorTest.cpp

## Purpose
Tests textual formatting behavior of `DumpDataExtractor` across addresses, offsets, scalar formats, vector formats, multiline output, and unsupported item sizes.

## Important APIs/data structures
Uses `DumpDataExtractor`, `DataBufferHeap`, `DataExtractor`, `StreamString`, `Format` enum values, and helpers `TestDumpWithAddress`, `TestDumpWithOffset`, `TestDumpImpl`, `TestDump`, and `TestDumpMultiLine`.

## Control flow
Fixture initializes FileSystem and HostInfo. Tests build small in-memory buffers, call `DumpDataExtractor` with specific formats and layout parameters, and compare exact output strings. Coverage includes base-address suppression, start offsets, null stream, strings, numeric formats, Unicode, vectors, float/NaN/Inf cases, char arrays, multiline address alignment, and error messages for unsupported byte sizes.

## Dependencies
Depends on LLDB data extraction/formatting utilities, host/file subsystems for target properties, C++ complex/numeric limits, and gtest.

## Integration points
Integrated into `LLDBCoreTests` to lock user-visible data formatting used by memory/register/object dumps.

## Risks
Exact string expectations are intentionally sensitive to formatting changes. Some floating-point output can be host-sensitive, and long double is avoided because representation varies.

## Test/build signals
Runtime signal is a gtest pass across many format cases. Build signal is successful linkage with core and utility support.
