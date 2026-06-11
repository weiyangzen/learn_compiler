# Research: sources/llvm-project/clang/test/CodeGen/func-aligned.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/func-aligned.c`
Purpose: verifies function alignment attribute lowering into LLVM IR. The only symbol is `foo`, declared `__attribute__((aligned(64)))`, and `FileCheck` expects `define ... align 64`. Dependencies are attribute parsing and function IR attribute emission on Darwin/x86_64. Integration role is tiny but ABI-relevant: backend consumers rely on IR alignment hints being preserved.
