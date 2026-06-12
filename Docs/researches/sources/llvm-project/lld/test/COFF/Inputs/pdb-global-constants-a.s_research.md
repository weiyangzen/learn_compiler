# Research: sources/llvm-project/lld/test/COFF/Inputs/pdb-global-constants-a.s

## Purpose
Assembly fixture generated from a C++ source with global constants and CodeView debug information. It tests PDB emission for `S_CONSTANT` records and build info from one translation unit.

## Important APIs/Data Structures
Defines `main`, `@feat.00`, CodeView directives `.cv_func_id`, `.cv_file`, `.cv_loc`, `.cv_linetable`, `.cv_filechecksums`, `.cv_stringtable`, `.debug$S` records including `S_COMPILE3`, `S_GPROC32_ID`, `S_FRAMEPROC`, `S_CONSTANT` names `Foo` and `Bar`, and `.debug$T` LF records including function/build info.

## Control Flow
The assembler emits CodeView sections and line/type records; lld reads them, relocates references to `main`, and writes corresponding PDB symbol/type/build information.

## Dependencies
Depends on LLVM assembler CodeView directives, x64 SEH annotations, and lld PDB writer support for global constants.

## Integration Points
Paired with `pdb-global-constants-b.s` to test duplicate or differing global constant records across translation units.

## Risks
Record sizes and literal byte encodings are hand-laid out. Changing constants or type indexes can alter PDB hash/type expectations.

## Test/Build Signals
Expected signals are successful assembly/link/PDB generation and PDB dump output containing constants `Foo` and `Bar` from `t.cpp` with expected values.

