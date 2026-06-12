# Research: sources/llvm-project/lldb/include/lldb/API/SBSourceManager.h

## Purpose
`SBSourceManager` is the public wrapper for displaying source text associated with a target. It provides source display operations around files and line numbers.

## Important APIs/Data Structures
The visible API includes constructors from nothing, copy, and `SBTarget`, assignment, destructor, and overloaded `DisplaySourceLinesWithLineNumbers` methods that write to `FILE *` or `SBStream` with line/context/current-line parameters. It wraps `lldb::TargetSP`.

## Control Flow
Clients obtain a source manager from `SBTarget::GetSourceManager`, then request source lines for a file/line range and output sink.

## Dependencies
Includes `SBDefines.h` and `<cstdio>`; uses `SBFileSpec`, `SBStream`, and target shared pointers.

## Integration Points
Integrates with `SBTarget`, `SBLineEntry`, UI/source listing commands, and script clients showing source around frames.

## Risks
Source display depends on file availability, path remapping, line bounds, and output sink validity. Missing source should be reported cleanly.

## Test/Build Signals
Tests should cover source display to streams/files, context before/after, current-line markers, missing files, invalid line numbers, and target path remapping.
