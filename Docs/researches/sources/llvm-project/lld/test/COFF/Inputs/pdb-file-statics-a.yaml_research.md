# Research: sources/llvm-project/lld/test/COFF/Inputs/pdb-file-statics-a.yaml

## Purpose
Large AMD64 COFF YAML object modeling one translation unit with file-static variables/functions and rich CodeView debug data. It tests PDB handling of file-local statics across multiple object files.

## Important APIs/Data Structures
Important structures include `.drectve`, multiple `.debug$S` and `.debug$T` sections, `.bss`, COMDAT `.text$mn`, `.xdata`, `.pdata`, static symbol `?x@@3HA`, external functions `?a@@YAXH@Z`, `?b@@YAXH@Z`, `main`, labels like `$LN5`/`$LN7`, and unwind/pdata symbols.

## Control Flow
yaml2obj materializes the debug-rich object; lld links it and translates CodeView type/symbol records into PDB streams while distinguishing file-static `x` from similarly named/static entities in companion objects.

## Dependencies
Depends on COFF YAML conversion, CodeView type and symbol record parsing, COMDAT/unwind handling, and lld PDB writer support for file-static records.

## Integration Points
Paired with `pdb-file-statics-b.yaml` in PDB tests that inspect globals, publics, and file-local symbol ownership.

## Risks
The large debug sections contain record sizes, type indexes, and relocations that must remain consistent. Small edits can corrupt PDB generation or change exact FileCheck output.

## Test/Build Signals
Expected signals are successful yaml2obj/link/PDB generation and PDB inspection showing file-static `x`, functions `a`/`main`, and correct separation from the companion translation unit.

