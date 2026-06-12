# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/PDB/SymbolFilePDB.h

## Purpose
Declares the DIA-backed `SymbolFilePDB` class, LLDB's legacy PDB reader implementation. The header defines the complete symbol-file interface surface used to translate PDB records into LLDB compile units, functions, line tables, variables, types, declarations, and namespaces.

## Important APIs/data structures
The class derives from `lldb_private::SymbolFileCommon` and overrides most `SymbolFile` parsing and lookup methods. Public APIs include plugin lifecycle methods, `CreateInstance`, `UseNativePDB`, parse methods, symbol-context resolution, variable/function/type searches, `GetTypeSystemForLanguage`, `GetPDBSession`, and `DumpClangAST`. Private data includes `m_comp_units`, `m_types`, `m_variables`, `m_public_names`, `m_sec_contribs`, `m_builtin_types`, `m_session_up`, `m_global_scope_up`, and three `UniqueCStringMap` function-name indexes.

## Control flow
The header shapes lazy parsing: compile-unit counts and compile units are private overrides, while public parse methods fill data on demand once LLDB requests a specific symbol feature. UID-based helpers map PDB symbol ids to LLDB compile units, types, variables, functions, and declaration contexts.

## Dependencies
Includes LLDB `SymbolFile`, `VariableList`, `UniqueCStringMap`, `UserID`, LLVM `DenseMap`, and LLVM PDB session/symbol declarations. The class relies on `PDBASTParser` forward declaration for type and declaration construction.

## Integration points
The class is registered through the plugin manager as `symbol-file.pdb`. Its methods are called by LLDB's module, breakpoint, expression, variable, and type systems whenever a PDB symbol file is selected by a symbol vendor.

## Risks
The interface stores many caches keyed by PDB ids or addresses, so cache invalidation and duplicate ids are important. The compile-unit index API assumes stable ordering from PDB enumeration. The header exposes a large override surface, increasing risk when the base `SymbolFile` contract changes.

## Test/build signals
Compilation validates that the class tracks the current `SymbolFile` virtual API. Tests should exercise UID resolution, function-name caches, line-table mapping, PDB session access, and native-vs-DIA selection behavior.
