# Research: sources/llvm-project/lldb/unittests/SymbolFile/PDB/SymbolFilePDBTests.cpp

## Purpose
This file tests LLDB's DIA-backed `SymbolFilePDB` plugin against prebuilt Windows EXE/PDB fixtures. It covers plugin selection, compile-unit resolution, header inline lookup, line tables, type lookup/completion, regex/max-match behavior, null-name handling, and symbol lookup/demangling.

## Important APIs/Data Structures
Important APIs include `SymbolFilePDB`, `ObjectFilePECOFF`, `PlatformWindows`, `TypeSystemClang`, `Module`, `ModuleSpec`, `SymbolContextList`, `SourceLocationSpec`, `LineTable`, `TypeResults`, `TypeMap`, `TypeQuery`, LLVM PDB `IPDBSession`, `PDBSymbolData`, and `PDBSymbolExe`. Helper methods compare `FileSpec`s, verify line entries, find compile units, and read global constant integers from the PDB session.

## Control Flow
The fixture setup initializes file-system, host, PE/COFF, DWARF, Clang type system, and PDB plugin state, sets the PDB reader to `dia`, and records fixture paths. Tests create modules from `test-pdb.exe` or `test-pdb-types.exe`, retrieve the symbol file, resolve source locations or types, and compare results against expected compile units, line entries, Clang type categories, byte sizes, and symbol names.

## Dependencies
The file depends on Windows COM initialization when `_WIN32`, LLDB PDB and PE/COFF plugins, the Windows platform plugin, DWARF plugin initialization, Clang type-system support, LLVM PDB APIs, and registered input artifacts `test-pdb.exe`, `test-pdb.pdb`, `test-pdb-types.exe`, and `test-pdb-types.pdb`.

## Integration Points
This is broad integration coverage for PDB symbol-file behavior in LLDB. It verifies interactions between object-file loading, PDB session queries, Clang AST construction, compile-unit/line-table lookup, type maps, and module-level symbol lookup.

## Risks
The tests are sensitive to exact fixture line numbers, addresses, type names, PDB reader availability, and DIA behavior. Some intentionally empty tests document unsupported lookup by symbol name for arrays/functions. Plugin initialization order matters because each test wants a fresh AST to avoid cross-test state.

## Test/Build Signals
Signals include exact ability flags, compile-unit counts, line-table sizes and addresses, type counts and byte sizes from PDB globals, regex/max-match counts, empty results for null names, and successful demangling of `?foo@@YAHH@Z` to `int foo(int)`.
