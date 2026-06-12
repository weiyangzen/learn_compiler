# Research: sources/llvm-project/lld/test/COFF/Inputs/pdb-scopes-b.yaml

## Purpose
This AMD64 COFF YAML fixture provides the companion scope-heavy object for `b.c`. It focuses on a single function `f` with two nested blocks and different scoped locals, supporting tests of PDB lexical scope merging across object files.

## Important APIs/Data Structures
The main structures are `.debug$S` CodeView records and `.debug$T` type records. Important records include `S_OBJNAME`, `S_COMPILE3`, `S_GPROC32_ID`, `S_FRAMEPROC`, `S_REGREL32`, `S_BLOCK32`, `S_END`, `S_PROC_ID_END`, `S_BUILDINFO`, `LF_PROCEDURE`, `LF_FUNC_ID`, `LF_STRING_ID`, `LF_SUBSTR_LIST`, and `LF_BUILDINFO`.

## Control Flow
The fixture declares object metadata for `b.obj`, opens procedure `f`, records stack-relative parameter/local `x`, then emits two nested block ranges. The first block contains local `y`; the second contains local `w`. Line records map offsets in `f` to lines 2-10 of `b.c`, and `.text$mn` relocations call external `g`.

## Dependencies
It depends on AMD64 COFF relocation support, CodeView scope record handling, and debug type index stability. The `.pdata` and `.xdata` sections provide unwind metadata linked to `$LN5` and `$unwind$f`.

## Integration Points
This file integrates with scope-related PDB tests as a second compilation unit. LLD must merge it with other objects while preserving `f`'s scoped variables and keeping the external reference to `g` as a normal code relocation.

## Risks
The two `S_BLOCK32` ranges have similar structure, so edits can accidentally swap or merge the lifetimes of `y` and `w`. The debug subsection has eight relocations; any offset drift in the YAML record layout can break scope address resolution.

## Test/Build Signals
Signals include successful materialization as AMD64 COFF, resolution of `.debug$S` relocations against `f`, preservation of local variables `x`, `y`, and `w`, and a PDB line table for `b.c` covering lines 2, 3, 4, 5, 6, 7, 8, and 10.
