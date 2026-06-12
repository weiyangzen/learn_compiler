# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/no_unique_address-alignment.cpp

## Purpose
This XFAIL test captures desired LLDB layout behavior for a struct using `[[no_unique_address]]` fields that overlap storage while preserving correct alignment and size.

## Important APIs/data structures
The source defines empty marker types and `OverlappingFields`, then queries `alignof(OverlappingFields)` and `sizeof(OverlappingFields)` in LLDB.

## Control flow
The file is compiled with DWARF for an Apple x86-64 target. LLDB runs expression commands for alignment and size and pipes the transcript to `FileCheck`.

## Dependencies
It uses `%clang`, `%lldb`, and `FileCheck`; the whole test is marked `XFAIL: *`.

## Integration points
It covers DWARF field layout reconstruction, Clang AST record layout synthesis, expression evaluation of `alignof`/`sizeof`, and C++20 no-unique-address handling.

## Risks
The expected behavior is currently failing, so this file serves as a regression target for future fixes. Incorrect overlap modeling can shift later fields or compute wrong record alignment.

## Test/build signals
The intended checks are `alignof(OverlappingFields) = 4` and `sizeof(OverlappingFields) = 8`.
