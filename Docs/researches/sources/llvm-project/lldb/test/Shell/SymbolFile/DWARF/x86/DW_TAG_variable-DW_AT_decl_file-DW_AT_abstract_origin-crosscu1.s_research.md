# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/DW_TAG_variable-DW_AT_decl_file-DW_AT_abstract_origin-crosscu1.s

## Purpose
This test verifies that a variable's declaration file inherited through `DW_AT_abstract_origin` from a different compile unit is resolved against the origin CU's line table.

## Important APIs/Data Structures
The first assembly file defines `main`, an inline variable declaration in CU 1, file-table entries for `inlinevarother.h`, `inlinevar1.c`, and `inlinevar.h`, and debug metadata that is linked with a companion CU defining `other`.

## Control Flow
Lit compiles this file together with the listed companion input assembly, runs LLDB, breaks at `other`, executes, disassembles, and runs `frame variable --show-declaration`.

## Dependencies
It is unsupported on Darwin and Windows, requires target x86_64, host Clang, the companion input file, LLDB, and FileCheck.

## Integration Points
The test targets cross-CU abstract-origin resolution, line table selection for declaration display, inline variable debug info, and frame-variable declaration printing.

## Risks
Using the referencing CU's file table would omit or misreport `inlinevar.h:2`. Cross-CU offset references are fragile when hand-edited.

## Test and Build Signals
Success is declaration-qualified output `inlinevar.h:2: (int) var = ...`.
