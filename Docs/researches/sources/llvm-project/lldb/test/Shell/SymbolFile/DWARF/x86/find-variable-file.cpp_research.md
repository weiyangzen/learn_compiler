# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/find-variable-file.cpp

## Purpose
This test verifies file-restricted variable lookup across two translation units, including normal DWARF, split DWARF, and DWARF v5 pubnames builds.

## Important APIs/data structures
The main file and `Inputs/find-variable-file-2.cpp` contain variables that should be separated by source filename. The important API is `lldb-test symbols --file=<name> --find=variable`.

## Control flow
The test builds and links two objects, searches variables for each filename, repeats with `-gsplit-dwarf`, then repeats with DWARF v5 pubnames and checks the names section.

## Dependencies
It requires `lld`, `%clangxx`, `ld.lld`, `llvm-readobj`, `lldb-test`, and `FileCheck`.

## Integration points
It tests LLDB compile-unit filtering, file path/basename matching, split-DWARF variable discovery, and accelerator table consistency.

## Risks
Filename filtering can overmatch both translation units, fail when split DWARF moves details into DWO files, or become dependent on absolute build paths.

## Test/build signals
Passing checks use `ONE` and `TWO` prefixes to verify each source file's variables are isolated, and `NAMES` confirms the accelerated build configuration.
