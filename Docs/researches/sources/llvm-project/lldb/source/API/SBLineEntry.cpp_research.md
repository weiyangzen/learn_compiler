# Research: sources/llvm-project/lldb/source/API/SBLineEntry.cpp

## Purpose
`SBLineEntry.cpp` implements the public wrapper for source line table entries. It exposes address range, file, line, column, synthetic mutation, equality, and textual description APIs.

## Important APIs/data structures
The wrapper owns a `std::unique_ptr<LineEntry>` in `m_opaque_up`. APIs include `GetStartAddress`, `GetEndAddress`, `GetSameLineContiguousAddressRangeEnd`, `GetFileSpec`, `GetLine`, `GetColumn`, `SetFileSpec`, `SetLine`, `SetColumn`, equality operators, `ref`, `get`, and `GetDescription`.

## Control flow
Construction copies an incoming `LineEntry` if provided. Accessors return empty wrappers or zero values when invalid. Setters call `ref()`, lazily allocating a `LineEntry`; `SetLine` marks an entry synthetic when no valid range exists. Equality compares underlying entries with `LineEntry::Compare` when both sides exist, otherwise compares pointer nullness.

## Dependencies
Dependencies include `LineEntry`, `SupportFile`, `SBAddress`, `SBFileSpec`, `SBStream`, `Utils::clone`, POSIX path limits, and instrumentation.

## Integration points
`SBLineEntry` is produced by `SBFrame::GetLineEntry` and module/symbol-context queries. It feeds source display, breakpoint location reporting, and debugger UI location formatting.

## Risks
`ref() const` dereferences without null checking, so callers must ensure validity before using it indirectly. `GetDescription` uses a fixed `PATH_MAX * 2` buffer. Synthetic line entries may lack address ranges but still carry source metadata.

## Test/build signals
Tests should include copied line entries, synthetic mutation, same-line contiguous range calculation, equality with null and non-null entries, and description output with/without columns. Build signals come from `LineEntry` layout or file support changes.
