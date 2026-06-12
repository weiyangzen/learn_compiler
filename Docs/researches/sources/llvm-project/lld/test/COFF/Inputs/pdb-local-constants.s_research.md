# Research: sources/llvm-project/lld/test/COFF/Inputs/pdb-local-constants.s

## Purpose
This assembly fixture emits a minimal x86_64 COFF object with CodeView records for constants. It distinguishes a local constant inside `main` from a global constant record so PDB generation can preserve constant debug symbols in the correct scope.

## Important APIs/Data Structures
The file uses assembler CodeView directives such as `.cv_func_id`, `.cv_file`, `.cv_loc`, `.cv_linetable`, `.cv_filechecksums`, and `.cv_stringtable`. It manually emits `.debug$S` records including `S_OBJNAME`, `S_COMPILE3`, `S_GPROC32_ID`, `S_FRAMEPROC`, `S_CONSTANT`, `S_PROC_ID_END`, and `S_BUILDINFO`. Its `.debug$T` type records include `LF_ARGLIST`, `LF_PROCEDURE`, `LF_FUNC_ID`, `LF_MODIFIER`, `LF_STRING_ID`, and `LF_BUILDINFO`.

## Control Flow
The executable code for `main` returns the immediate value `444`. Debug flow starts with compile metadata, opens a function symbol for `main`, emits a frame record, emits an in-function `S_CONSTANT` named `i` with value `123`, closes the procedure, then emits a global `S_CONSTANT` named `g_const` with value `321`. The type stream supplies `main`'s function type, a const-int modifier, and build-info strings.

## Dependencies
The fixture depends on COFF assembly support for CodeView directives and on consumers recognizing raw CodeView record numbers. It also depends on section-relative and section-index relocations emitted by `.secrel32 main` and `.secidx main`.

## Integration Points
The file integrates with tests that assemble source directly rather than using YAML. It feeds LLD/PDB code paths that merge symbol subsections, maintain lexical function scope, and distinguish procedure-local constants from global constants.

## Risks
Because the CodeView records are hand-emitted, record lengths, padding, and type indices are easy to break. The local constant is only scoped correctly if it remains between `S_GPROC32_ID` and `S_PROC_ID_END`; moving it changes the intended test behavior.

## Test/Build Signals
Signals include successful assembly to a COFF object, correct `.debug$S` and `.debug$T` section formation, a valid line table for `local_constant.cpp`, preservation of `i = 123` under `main`, and preservation of `g_const = 321` at global symbol scope.
