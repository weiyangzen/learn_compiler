# Research: sources/llvm-project/clang/test/CodeGen/catch-alignment-assumption-builtin_assume_aligned-three-params.cpp

Source group: `group-005759-8884ab781fad`
Grouped report: `Docs/researches/groups/group-005759-8884ab781fad_research.md`

## `sources/llvm-project/clang/test/CodeGen/catch-alignment-assumption-builtin_assume_aligned-three-params.cpp`
Purpose: constant-offset builtin alignment assumption test. Important symbols/configuration: `return __builtin_assume_aligned(x, 0x100000000, 42);`. Dependencies/integration: same sanitizer and `llvm.assume` mechanics as the variable-offset version, but with constant folding in the check math. Risks/study notes: baseline for the 3-argument builtin form.
