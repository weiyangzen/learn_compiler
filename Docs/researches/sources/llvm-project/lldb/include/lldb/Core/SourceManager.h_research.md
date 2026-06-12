# Research: sources/llvm-project/lldb/include/lldb/Core/SourceManager.h

## Purpose
Provides cached source-file access and default source location tracking for displaying source lines in the debugger.

## Important APIs/Data Structures
`SourceManager::File` caches a support file, line offsets, line count, modification time, checksum, and warning state. It exposes `GetLine`, `GetLineOffset`, `GetLineLength`, `GetNumLines`, `GetTimestamp`, and `Dump`. `SourceFileCache` stores loaded files. `SupportFileAndLine` pairs a support file with a line.

## Control Flow
The manager resolves a `SupportFile` to a cached `File`, lazily reads line offsets/content, and tracks the last/default file and line for source display commands. Default source position can be set and queried independently from a particular display request.

## Dependencies
Uses `SupportFile`, `Checksum`, `Stream`, `Target`, `SymbolContextList`, `RegularExpression`, LLVM time utilities, and shared pointers.

## Integration Points
Source-listing commands and breakpoint reporting use it to map debugger state to file contents and stable line offsets.

## Risks
Stale files, checksum mismatch warnings, and source-map modification IDs can make displayed source diverge from debug info if not invalidated correctly.

## Test/Build Signals
Tests should verify line caching, source-map invalidation, missing files, checksum warning once-flags, and default file/line state.
