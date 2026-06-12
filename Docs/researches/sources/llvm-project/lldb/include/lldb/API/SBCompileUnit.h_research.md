# Research: sources/llvm-project/lldb/include/lldb/API/SBCompileUnit.h

## Purpose
`SBCompileUnit` wraps a debug-info compile unit. It exposes source file identity, line tables, support files, types, language, and descriptions.

## Important APIs and Data Structures
Methods include validity, `GetFileSpec`, line-entry count/access, line-entry search overloads, support-file count/access/search, `GetTypes`, `GetLanguage`, equality operators, and `GetDescription`. Private storage is `lldb_private::CompileUnit *`.

## Control Flow
Clients obtain compile units from modules or symbol contexts, query line information and support files, search for line entries, or enumerate types constrained by a type-class mask.

## Dependencies
The header includes `SBDefines.h` and `SBFileSpec.h`, and references `SBLineEntry`, `SBTypeList`, `SBStream`, and private compile unit types.

## Integration Points
`SBCompileUnit` connects modules, addresses, frames, and symbol contexts to source-level data. It supports source lookup and breakpoint/location resolution workflows.

## Risks
The pointer-backed wrapper depends on module/debug-info lifetime. Line search semantics differ between exact and non-exact matching. Support-file indexing must match debug-info producer conventions.

## Test/Build Signals
Tests should inspect compile units from known debug info, line entry searches, support file searches, type enumeration, and language reporting. Header compile and bindings are build signals.
