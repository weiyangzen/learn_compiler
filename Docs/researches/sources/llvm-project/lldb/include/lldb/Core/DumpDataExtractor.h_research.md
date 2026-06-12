# Research: sources/llvm-project/lldb/include/lldb/Core/DumpDataExtractor.h

## Purpose
`DumpDataExtractor.h` declares utility functions for formatting raw bytes held by a `DataExtractor` into LLDB streams. It centralizes memory/data dump behavior including formats, line layout, base addresses, bitfields, execution context, and optional memory tags.

## Important APIs/Data Structures
`DumpDataExtractor` takes a `DataExtractor`, `Stream`, offset, `lldb::Format`, item byte size/count, items per line, base address, bitfield size/offset, optional `ExecutionContextScope`, and a memory-tag flag. `DumpHexBytes` prints raw source bytes with fixed bytes per line and optional base address.

## Control Flow
The caller supplies data and layout parameters. The dumper reads items from the requested offset, formats each item, emits line breaks after `num_per_line`, and prefixes lines with `base_addr + offset` when a valid base address is provided. For bitfields, callers repeat the function over the same byte range with different bit offsets.

## Dependencies
The functions depend on `DataExtractor`, `Stream`, LLDB format/address typedefs, and `ExecutionContextScope` for language/address/memory-tag lookups.

## Integration Points
These helpers underpin debugger commands and API paths that need consistent memory, register backing-data, or object-data dumps.

## Risks
The `Stream *` must be non-null. Invalid combinations of format, item size, count, and offset can produce truncated output depending on implementation behavior. Memory tags only apply when both execution context and valid base address are available.

## Test/Build Signals
Tests should cover endian-aware extraction, byte/word/string formats, address prefixes, bitfield display, invalid address behavior, and memory tag inclusion. Build failures would most likely follow signature drift in `DataExtractor`, `Format`, or execution-context APIs.
