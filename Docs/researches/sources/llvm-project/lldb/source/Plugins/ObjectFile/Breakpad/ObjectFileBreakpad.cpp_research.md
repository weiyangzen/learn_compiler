# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/Breakpad/ObjectFileBreakpad.cpp

## Purpose
This file implements LLDB's Breakpad object-file plugin, treating Breakpad text symbol files as debug-info object files.

## Important APIs/data structures
Key APIs include `Header::parse`, plugin lifecycle methods, `CreateInstance`, `GetModuleSpecifications`, `ParseHeader`, `ParseSymtab`, and `CreateSections`. The object stores `ArchSpec m_arch` and `UUID m_uuid`.

## Control flow
Creation maps or reuses file data, converts virtual extractors to contiguous extractors, parses the first `MODULE` line and optional second `INFO CODE_ID` line, remaps the whole file if needed, and constructs `ObjectFileBreakpad`. Section creation scans the text line by line, classifies each record, groups line and inline records under function sections, and creates synthetic sections spanning byte ranges.

## Dependencies
The implementation depends on `BreakpadRecords`, LLDB `PluginManager`, `ModuleSpec`, `Section`, `DataExtractor`, and `ObjectFile` mapping helpers.

## Integration points
It registers as the `breakpad` object-file plugin. It returns type `eTypeDebugInfo`, has no executable sections, and leaves symbol parsing to Breakpad symbol-file support or later debug-info processing.

## Risks
Only file-backed creation is implemented; memory-backed creation returns null. Header parsing assumes the first line is `MODULE` and only inspects the next line for `INFO`. A duplicated `MapFileData` call appears in the full-file remap branch and should be harmless but wasteful.

## Test/build signals
Tests should validate module specs from Breakpad files, UUID preference for Linux-style `INFO CODE_ID`, fallback to module ID, synthetic section boundaries, sparse extractor safety, and rejection of malformed headers.
