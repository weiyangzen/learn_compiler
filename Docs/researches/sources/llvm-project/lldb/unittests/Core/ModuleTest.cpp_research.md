# Research: sources/llvm-project/lldb/unittests/Core/ModuleTest.cpp

## Purpose
This test verifies module function lookup with multiple language plugins and symbol-context resolution preference for exact symbol matches.

## Important APIs/data structures
It uses `Module`, `PluginManager`, `Language`, `ModuleFunctionSearchOptions`, `SymbolContextList`, `Address`, `SymbolContext`, YAML-generated ELF files, and a local mock language plugin that returns bogus selector lookup info.

## Control flow
`FindFunctionsCppMangledName` registers C++ and mock language plugins, creates an ELF module containing a C++ mangled `std::vector<int>::size()` symbol, and verifies auto function lookup finds the C++ demangled result despite the mock plugin. `ResolveSymbolContextForAddressExactMatch` creates an ELF with an outer function containing an inner function address and verifies resolving address `0x1050` picks the exact `inner_function` symbol.

## Dependencies
The file depends on filesystem/host support, ELF and symtab plugins, C++ language plugin, plugin manager, target language APIs, testing utilities, and GoogleTest.

## Integration points
It is part of `LLDBCoreTests` and protects module lookup paths used by symbolication, breakpoint resolution, and function searches.

## Risks
The mock plugin manipulates global plugin state through `SubsystemRAII`, so isolation matters. The symbol-context test depends on exact section/address construction from the YAML fixture.

## Test/build signals
Passing confirms C++ lookup data is not corrupted by other language plugins and exact symbol matches are preferred over containing symbols.
