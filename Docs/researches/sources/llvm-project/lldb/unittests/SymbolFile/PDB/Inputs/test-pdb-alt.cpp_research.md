# Research: sources/llvm-project/lldb/unittests/SymbolFile/PDB/Inputs/test-pdb-alt.cpp

## Purpose
This source fixture contributes a second compiland to the `test-pdb` executable/PDB pair. It defines `bar` while including the same header used by `test-pdb.cpp`, creating line and inline contributions for header lookup tests.

## Important APIs/Data Structures
The file includes `test-pdb.h` and defines `int bar(int n)`. The comments document MSVC `cl` and `link` commands for producing the combined debug executable.

## Control Flow
`bar` returns `n - 1`. The meaningful test behavior is the generated debug information, especially that this translation unit includes the inline header chain.

## Dependencies
It depends on `test-pdb.h`, which includes `test-pdb-nested.h`. Build comments assume MSVC-style debug info generation with `/Zi` and linking with `test-pdb.obj`.

## Integration Points
The generated compiland lets PDB tests verify that resolving a header with inline contributions can return multiple compile units: the main source and this alternate source.

## Risks
Changing included headers or line layout can alter PDB line-table expectations. Removing `bar` would break `main` in `test-pdb.cpp` and change symbol lookup behavior.

## Test/Build Signals
Signals are successful compilation into the fixture executable/PDB and PDB tests finding `test-pdb-alt.cpp` as a compiland contributing header inline line records.
