# Research: sources/llvm-project/lldb/source/API/SBSourceManager.cpp

## Purpose
`SBSourceManager.cpp` implements public source display helpers tied either to a debugger or a target.

## Important APIs/data structures
The private `SourceManagerImpl` stores weak debugger and target pointers. It exposes `DisplaySourceLinesWithLineNumbers`, which chooses target source manager first and debugger source manager second. `SBSourceManager` owns the implementation and exposes constructors from `SBDebugger` or `SBTarget`, copy/assignment, and display methods with or without a column.

## Control flow
Display APIs validate a file spec and implementation. The no-column overload passes column zero to the column-aware overload. The implementation wraps the file in `SupportFile`, then calls `SourceManager::DisplaySourceLinesWithLineNumbers` on target or debugger source manager and writes to the provided stream.

## Dependencies
Dependencies include `Debugger`, `Target`, `SourceManager`, `SupportFile`, `SBFileSpec`, `SBStream`, and instrumentation.

## Integration points
This API is used by clients and command implementations that need source text with line numbers around a location, respecting target-specific source management when available.

## Risks
If both weak pointers expire, display returns zero lines. `SBSourceManager` copy/assignment assumes `rhs.m_opaque_up` is non-null. The stream pointer comes from `SBStream::get`; a null stream would rely on lower-level behavior.

## Test/build signals
Tests should cover debugger-backed and target-backed source display, missing file behavior, context-before/after, current-line marker, column-aware display, and expired target/debugger handling. Build signals include `SourceManager` signature changes.
