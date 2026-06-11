# Research: sources/llvm-project/clang/test/CodeGen/microsoft-64bit-struct-align.cpp

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/microsoft-64bit-struct-align.cpp`
Purpose: validates Microsoft 64-bit global alignment rules for small structs on Windows targets. Key symbols/config: several struct sizes from 1 to 64 bytes and expected global `align` values 1/4/8/16; integration role is ABI layout coverage for MSVC-style data alignment; study note is alignment jumps are size-threshold driven, not “natural C array member” driven.
