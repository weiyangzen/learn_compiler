# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/Inputs/DW_TAG_variable-DW_AT_decl_file-DW_AT_abstract_origin-crosscu2.s

## Purpose
This companion assembly input supplies the second compile unit for the cross-CU abstract-origin variable declaration test.

## Important APIs/Data Structures
The file defines function `other`, line table entries for `inlinevar2.c` and `inlinevar.h`, a compile unit, an inlined subroutine using `DW_AT_abstract_origin`, and a variable DIE with `DW_AT_location` plus cross-CU `DW_AT_abstract_origin`.

## Control Flow
It is not run alone; it is compiled together with `DW_TAG_variable-DW_AT_decl_file-DW_AT_abstract_origin-crosscu1.s`. At runtime LLDB breaks in `other`, where this CU's inlined variable instance is visible.

## Dependencies
It depends on the primary test file for RUN lines, host Clang assembly support, x86_64 target conventions, and LLDB's cross-CU reference resolution.

## Integration Points
The file provides the referencing CU that forces LLDB to distinguish the location CU from the declaration-origin CU when showing frame-variable declarations.

## Risks
As an input fixture, it can be accidentally changed without direct FileCheck lines in this file. Cross-CU ref_addr values and file-table numbering are especially brittle.

## Test and Build Signals
The observable signal is in the primary test: `frame variable --show-declaration` must report `inlinevar.h:2` for `var` while stopped in `other`.
