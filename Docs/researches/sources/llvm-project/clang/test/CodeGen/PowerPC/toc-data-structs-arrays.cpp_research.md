# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/toc-data-structs-arrays.cpp

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/toc-data-structs-arrays.cpp`
Purpose: Tests TOC-data eligibility boundaries for small structs and arrays on 32-bit vs 64-bit AIX.

Important symbols/configuration: Struct sizes 4/5/8/9 and array sizes 4/6/8/10 bytes via `short` arrays. `func_a` references them.

Dependencies: AIX/XCOFF `-mtocdata`, object-size/pointer-size rules.

Integration role: Captures that eligibility threshold depends on pointer width: more objects qualify on 64-bit than 32-bit.

Risks: Size accounting for padded structs and arrays must match ABI layout, not nominal field counts.

Study notes: `a5`, `a8`, `c`, `d` illustrate the cutoff differences clearly between `CHECK32` and `CHECK64`.
