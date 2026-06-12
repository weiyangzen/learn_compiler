# Research: sources/llvm-project/lldb/include/lldb/Utility/StreamString.h

## Purpose
`StreamString` is a concrete `Stream` implementation backed by `std::string`. It captures formatted LLDB stream output as text.

## Important APIs/Data Structures
`StreamString` derives from `Stream`, stores `std::string m_packet`, and implements `Flush`, `Clear`, `Empty`, `GetSize`, `GetSizeOfLastLine`, `GetString`, `GetData`, `FillLastLineToColumn`, and `WriteImpl`.

## Control Flow
Callers format into the object through `Stream` APIs. `WriteImpl` appends bytes to `m_packet`; consumers then read the content through `GetString` or `GetData`. `FillLastLineToColumn` pads the current last line to a target column using a chosen fill character.

## Dependencies
The header depends on `Stream`, LLDB enumerations, LLVM `StringRef`, and standard string/cstddef/cstdint.

## Integration Points
It is widely used for building command output fragments, diagnostics, hashes in `ScriptedMetadata`, packet text through `StreamGDBRemote`, and any API needing a `Stream` sink with later string access.

## Risks
The underlying string may contain embedded null bytes if callers write raw data, so `GetData` as a C string can be misleading. Appends can invalidate previously held `StringRef` or `char *` views. Padding assumes column width is byte-count based, not display-width aware.

## Test/Build Signals
Tests should cover ordinary writes, embedded nulls, clear/empty behavior, last-line size, fill-to-column behavior, and base `Stream` formatting inherited by this concrete class.
