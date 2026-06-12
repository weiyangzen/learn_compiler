# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/NativePDB/CompileUnitIndex.cpp

## Purpose
`CompileUnitIndex.cpp` implements lazy indexing of PDB compilands. It gathers module debug streams, compile options, object names, build info, inlinee line data, string/checksum subsections, and source-file lists into `CompilandIndexItem` objects.

## Important APIs/data structures
Important helpers parse `S_COMPILE3`, `S_OBJNAME`, and `S_BUILDINFO` records into `CompilandIndexItem`. `ParseInlineeLineTableForCompileUnit` builds `m_inline_map` from `DebugInlineeLinesSubsectionRef`. `CompileUnitIndex::GetOrCreateCompiland` is the main entry point and caches each compiland by module index.

`GetMainSourceFile` reconstructs the main source path from LF_BUILDINFO argument indices: working directory and source file name.

## Control flow
`GetOrCreateCompiland` checks the cache, obtains the module descriptor and module stream from DBI, creates a `ModuleDebugStreamRef`, reloads it, parses extended info and inlinee lines, initializes string/checksum references from the PDB string table, then builds the file list with the main source file first. If the module stream is missing or reload fails, it creates an item with an empty debug stream and logs errors.

`IsMainFile` compares source paths directly, through filesystem equivalence, and through native path normalization with case-insensitive comparison.

## Dependencies
The implementation depends on `CompileUnitIndex.h`, `PdbIndex`, `PdbUtil`, LLVM CodeView symbol/type deserializers, PDB DBI/module/debug streams, MSF mapped streams, string tables, filesystem path utilities, and LLDB logging/assertion utilities.

## Integration points
`PdbIndex` owns a `CompileUnitIndex` and uses it for symbol reads and address lookups. `PdbAstBuilderClang`, variable parsing, line parsing, and symbol-file APIs consume `CompilandIndexItem` data.

## Risks
The main-file heuristic depends on build-info availability and filesystem path behavior. Missing PDB string tables or module streams degrade source-file and checksum information. `ParseExtendedInfo` stops after finding three target record kinds, so duplicate or malformed records may leave partial state.

## Test/build signals
Tests should cover PDB modules with normal streams, missing streams, failed reloads, build-info-derived main source files, source-file ordering, inlinee-line maps, and error logging for malformed records.
