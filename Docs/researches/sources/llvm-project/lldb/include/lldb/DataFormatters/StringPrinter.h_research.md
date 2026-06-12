# Research: sources/llvm-project/lldb/include/lldb/DataFormatters/StringPrinter.h

## Purpose
Provides templated string reading and dumping helpers for ASCII, UTF-8, UTF-16, and UTF-32 strings.

## Important APIs/Data Structures
`StringPrinter` defines `StringElementType`, printable element type, escape style, and zero-termination policy. `DumpToStreamOptions` controls stream, prefix/suffix, quote char, source size, escaping, max length, and escape style. `ReadStringAndDumpToStreamOptions` adds target address and target shared pointer. `ReadBufferAndDumpToStreamOptions` adds a `DataExtractor` buffer and truncation flag.

## Control Flow
Callers configure options from a `ValueObject` or explicit location/data, then instantiate `ReadStringAndDumpToStream` or `ReadBufferAndDumpToStream` for the element width. The implementation reads memory or buffer data, applies termination and escaping, and writes to the stream.

## Dependencies
Uses `Address`, `DataExtractor`, `Stream`, `TargetSP`, `ValueObject`, and formatter value settings.

## Integration Points
String summaries and language/runtime formatters use this to produce escaped, capped string output consistently.

## Risks
Incorrect source size, target memory failures, encoding errors, and termination policy differences can truncate or overread displayed strings.

## Test/Build Signals
Tests should cover all element widths, C++ and Swift escaping, embedded zeros, trailing zeros, max-length caps, truncation, and invalid target memory.
