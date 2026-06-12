# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/unknown-udt-decl.ll

## Purpose
LLVM IR regression test for NativePDB handling of an unknown or declaration-only user-defined type in debug metadata.

## Important APIs/Data Structures
Defines `main` in LLVM IR with debug metadata that includes a UDT declaration. The important structures are DI metadata nodes and PDB type records generated from them.

## Control Flow
The IR is built with clang-cl and nodefaultlib, then `lldb-test symbols` parses the resulting executable. FileCheck validates the expected symbol output around the unknown UDT case.

## Dependencies
Requires `system-windows`, `%build`, clang-cl, `lldb-test`, and FileCheck. It relies on LLVM IR debug metadata being converted into PDB records.

## Integration Points
Targets NativePDB type recovery for incomplete UDT declarations produced outside normal C++ source parsing.

## Risks
Unknown UDT declarations can be dropped, incorrectly completed, or crash the type importer. The test is narrow so regressions surface in `lldb-test symbols` output.

## Test/Build Signals
Passing means the symbols dump contains the checked handling of the UDT declaration and completes without parser failure. Local directives include: ; REQUIRES: system-windows; ; RUN: %build --compiler=clang-cl --nodefaultlib -o %t.exe -- %s; ; RUN: lldb-test symbols %t.exe | FileCheck %s The file contains 1 CHECK-related assertion line(s).
