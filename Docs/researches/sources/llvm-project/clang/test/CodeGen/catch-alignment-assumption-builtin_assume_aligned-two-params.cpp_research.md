# Research: sources/llvm-project/clang/test/CodeGen/catch-alignment-assumption-builtin_assume_aligned-two-params.cpp

Source group: `group-005759-8884ab781fad`
Grouped report: `Docs/researches/groups/group-005759-8884ab781fad_research.md`

## `sources/llvm-project/clang/test/CodeGen/catch-alignment-assumption-builtin_assume_aligned-two-params.cpp`
Purpose: constant-alignment, zero-offset builtin assumption test. Important symbols/configuration: `return __builtin_assume_aligned(x, 0x100000000);`. Dependencies/integration: simplest builtin-to-`llvm.assume` lowering plus UBSan alignment handler coverage. Risks/study notes: best entry point before reading the more complex offset and polymorphism variants.
