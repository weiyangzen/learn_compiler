# Research: sources/llvm-project/lld/test/COFF/symbolizer-line-numbers.s

## Purpose
Checks that linked PDB line tables allow `llvm-symbolizer` to map relative addresses to functions, inline callers, and source lines.

## Important APIs/Data Structures
`llvm-mc`, `lld-link -pdb -debug`, `llvm-symbolizer --relative-address`, CodeView `.cv_loc`, and PDB line information.

## Control Flow
Assembly derived from a simple C++ call chain is linked with debug info. The symbolizer is asked for several addresses spanning ordinary and inlined code, and the output is matched against function and source-line expectations.

## Dependencies
Depends on CodeView function/line records, PDB line stream generation, and symbolizer lookup against PE/PDB pairs.

## Integration Points
Validates the practical debugger-facing result of LLD's PDB line-info writing.

## Risks
Address-to-line drift makes diagnostics, stack traces, and coverage reports point at the wrong source locations.

## Test/Build Signals
Expected symbolizer frames include `f1(int)`, `f2(int)`, inlined `f1`, and `t.cpp` line/column positions.
