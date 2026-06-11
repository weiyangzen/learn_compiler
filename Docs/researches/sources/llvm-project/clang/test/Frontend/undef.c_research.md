# Research: sources/llvm-project/clang/test/Frontend/undef.c

Source group: `group-005824-9066a5b0410c`
Grouped report: `Docs/researches/groups/group-005824-9066a5b0410c_research.md`

## `sources/llvm-project/clang/test/Frontend/undef.c`
Purpose: ensures `-undef` still works correctly when preprocessing assembler-with-cpp input. The single `#ifndef __ASSEMBLER__` proves the frontend picks assembler preprocessing semantics.
