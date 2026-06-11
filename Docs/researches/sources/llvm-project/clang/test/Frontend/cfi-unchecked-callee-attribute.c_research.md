# Research: sources/llvm-project/clang/test/Frontend/cfi-unchecked-callee-attribute.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/cfi-unchecked-callee-attribute.c`
Purpose: C semantic tests for `cfi_unchecked_callee` usage, decay, casts, comparisons, improper targets, and argumentless attribute syntax. Symbols/config: checked/unchecked pointers and typedefs. Deps/integration: type system and attribute propagation. Risks/study: warnings should appear only on implicit attribute-dropping conversions, not explicit casts or comparisons.
