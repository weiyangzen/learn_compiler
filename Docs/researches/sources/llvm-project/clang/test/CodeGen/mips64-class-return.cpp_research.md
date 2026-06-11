# Research: sources/llvm-project/clang/test/CodeGen/mips64-class-return.cpp

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/mips64-class-return.cpp`
Purpose: checks N64 ABI classification of returned and passed C++ class objects. Key symbols/config: classes `B0/D0/B1/D1/D2`, globals `gd0/gd1/gd2`, return of `D0`/`D1`, and parameter passing for `D2`/`D0` as coerced in-register tuples; integration role is C++ aggregate ABI coverage on MIPS64; study note is empty-base and mixed scalar layout affect whether the IR tuple uses integer vs FP element types.
