# Research: sources/llvm-project/bolt/test/lsda-section-name.cpp

## Purpose
This C++ test checks that BOLT can disassemble binaries whose exception LSDA section has been renamed from `.gcc_except_table` to `.gcc_except_table.main`.

## Important APIs and Data Structures
Important constructs are `MyException`, `divide()`, and `main()` with C++ try/catch blocks. The important binary data is the renamed LSDA section containing exception table metadata.

## Control Flow
The test compiles and links with lld, renames the LSDA section using `llvm-objcopy`, verifies the section name with `llvm-readelf`, and runs `llvm-bolt` on the result.

## Dependencies
It depends on C++ exception support, clang++, lld, `llvm-objcopy`, `llvm-readelf`, and BOLT's LSDA discovery.

## Integration Points
It integrates BOLT exception-table parsing with noncanonical section naming produced or transformed by external tools.

## Risks
The risk is that BOLT might only scan exact section names and miss suffixed LSDA sections, leading to bad exception metadata after rewriting.

## Test/Build Signals
Signals are readelf showing `.gcc_except_table.main` and BOLT completing without error.
