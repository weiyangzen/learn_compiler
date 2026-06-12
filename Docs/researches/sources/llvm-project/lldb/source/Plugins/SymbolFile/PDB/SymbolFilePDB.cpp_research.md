# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/PDB/SymbolFilePDB.cpp

## Purpose
Implements LLDB's DIA-backed Microsoft PDB `SymbolFile` plugin. It loads PDB data for PE/COFF modules, exposes compile units, functions, line tables, variables, types, declarations, namespaces, and public symbols, and delegates C/C++ AST construction to `PDBASTParser`.

## Important APIs/data structures
Key entry points are `Initialize`, `CreateInstance`, `CalculateAbilities`, `InitializeObject`, `ParseCompileUnitAtIndex`, `ParseFunctions`, `ParseLineTable`, `ResolveSymbolContext`, `FindFunctions`, `FindTypes`, and `AddSymbols`. The file uses `llvm::pdb::IPDBSession`, `PDBSymbolExe`, `PDBSymbolCompiland`, `PDBSymbolFunc`, `PDBSymbolData`, `PDBSymbolPublicSymbol`, and LLDB `CompileUnit`, `Function`, `LineTable`, `Variable`, `Type`, `CompilerDeclContext`, and `Symtab`. Local helpers cache function names, public names, compile units, variables, types, and section contributions.

## Control flow
Plugin initialization registers both native PDB and this DIA plugin, but `CreateInstance` returns null when the native reader setting is active. Ability calculation lazily opens a PDB from the executable or explicit symbol file, then inspects PDB tables to advertise compile unit, function, block, variable, type, and line-table support. Parsing flows from compilands to LLDB compile units, from PDB functions to LLDB functions, from source files/line numbers to `LineTable`, and from PDB data symbols to LLDB variables with converted DWARF expressions.

## Dependencies
Depends on LLVM DebugInfoPDB, optional DIA SDK availability, LLDB plugin manager, module/object-file APIs, `TypeSystemClang`, `PDBASTParser`, `PDBLocationToDWARFExpression`, and MSVC name parsing helpers. It also consumes generated property includes from `SymbolFilePDBProperties.td`.

## Integration points
Registered as symbol-file plugin `pdb`; feeds LLDB's module symbol vendor with PDB-backed symbol information. It sets the active symbol file on the module type system and contributes symbols to the object symtab. Source lookup and address lookup integrate with `SymbolContextList`, breakpoints, expression parsing, and variable inspection.

## Risks
Reader selection is subtle because default/native/DIA behavior depends on settings, environment variables, platform, and build options. Several paths have FIXME comments around compile-unit attribution for variables and duplicate/ambiguous PDB data. Regex type search is intentionally expensive. Some code assumes stable compiland ordering and initialized PDB session/global scope.

## Test/build signals
Build requires generated PDB property headers and LLVM PDB support; DIA mode is only meaningful when built with DIA on Windows. Useful tests should cover reader selection, explicit symbol-file fallback, compile-unit counting with `* Linker *`, line lookup, address lookup, global/local variable parsing, type completion, and public symbol injection.
