# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/AuxVector.cpp

## Purpose
`AuxVector.cpp` implements parsing and logging for ELF auxiliary vectors extracted from target process data. It converts a raw `DataExtractor` stream into a queryable map of auxv entry type to value.

## Important APIs/data structures
The file implements `AuxVector::AuxVector`, `ParseAuxv`, `GetAuxValue`, `DumpToLog`, and `GetEntryName`. The primary data structure is `m_auxv_entries`, an `unordered_map<uint64_t, uint64_t>`.

## Control flow
Construction immediately calls `ParseAuxv`. Parsing reads pairs using `DataExtractor::GetAddress` with the target address byte size, stops at `AUXV_AT_NULL`, skips `AUXV_AT_IGNORE`, and records later values by entry type. Lookups return `std::optional<uint64_t>`.

## Dependencies
It depends on `AuxVector.h`, `lldb_private::DataExtractor`, `lldb_private::Log`, and LLDB logging macros.

## Integration points
Process plugins use auxv data to discover runtime properties such as page size, program headers, entry point, hardware capabilities, and platform strings.

## Risks
The parser assumes auxv type and value use the address-sized integer format in the extractor. Duplicate entries overwrite previous values, and malformed data simply stops when insufficient bytes remain.

## Test/build signals
Build coverage is through `lldbPluginProcessUtility`. Tests should cover 32-bit and 64-bit extractors, null termination, ignored entries, unknown entry names, and platform-specific HWCAP values.
