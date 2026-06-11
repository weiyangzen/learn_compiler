# Research: sources/llvm-project/clang/test/SemaOpenCLCXX/private-access-specifier.cpp

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaOpenCLCXX/private-access-specifier.cpp`
Purpose: regression test that plain C++ `private` is not misparsed as an OpenCL address-space qualifier outside OpenCL mode. Important symbols: `struct B`, malformed `private int* i`, `bar(private int*)`. Dependencies: `-pedantic -fsyntax-only -verify` in regular C++ mode. Integration role: protects lexer/parser mode separation between OpenCL keywords and standard C++ access control syntax. Risks: relies on exact parser recovery diagnostics. Study notes: both errors are intentionally from ordinary C++ parsing, not OpenCL semantics.
