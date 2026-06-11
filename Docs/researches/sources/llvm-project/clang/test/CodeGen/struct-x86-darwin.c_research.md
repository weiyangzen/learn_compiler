# Research: sources/llvm-project/clang/test/CodeGen/struct-x86-darwin.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/struct-x86-darwin.c`
Purpose: validates Darwin i386 record layout and bitfield packing via `-fdump-record-layouts-simple`. Global instances force layout emission for ordinary structs and multiple bitfield patterns, and FileCheck matches both LLVM struct types and `CGBitFieldInfo` offsets/sizes. Integration role is ABI layout correctness rather than executable IR behavior.
