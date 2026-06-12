# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/find-basic-type.cpp

## Purpose
This test validates LLDB type lookup for basename, exact qualified name, compiler context, absent names, and accelerator-table-backed searches.

## Important APIs/data structures
The source defines multiple types named `foo` or containing `foo` in different scopes. The exercised command is `lldb-test symbols --find=type` with `--name`, `--context`, and exact `::foo` qualification.

## Control flow
The test builds Linux ELF without pubnames, Mach-O DWARF, and Linux DWARF v5 with pubnames, then repeats the same type searches against each artifact.

## Dependencies
It requires `lld`, `%clangxx`, `ld.lld`, `llvm-readobj`, `lldb-test`, and `FileCheck`.

## Integration points
It targets LLDB's DWARF type index, qualified-name matching, accelerator table interpretation, and compiler-context emission for Clang-backed types.

## Risks
Type lookup can return too many results for exact global queries, drop nested types, or produce different behavior when `.debug_names` is used instead of full DWARF scanning.

## Test/build signals
Expected checks distinguish `NAME`, `EXACT`, `CONTEXT`, and `EMPTY` output and confirm the accelerated build contains the expected names section.
