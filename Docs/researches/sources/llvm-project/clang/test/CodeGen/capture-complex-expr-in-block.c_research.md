# Research: sources/llvm-project/clang/test/CodeGen/capture-complex-expr-in-block.c

Source group: `group-005759-8884ab781fad`
Grouped report: `Docs/researches/groups/group-005759-8884ab781fad_research.md`

## `sources/llvm-project/clang/test/CodeGen/capture-complex-expr-in-block.c`
Purpose: regression test for capturing and using a `_Complex double` inside an Objective-C/C blocks closure. Important symbols/configuration: block type `BLOCK`, captured variable `c`, inner variable `z`, and expected loads from the real/imaginary fields in the generated block invoke helper. Dependencies/integration: exercises block capture layout and complex-number representation lowering on Darwin with `-fblocks`. Risks/study notes: small but useful for ensuring complex lvalues are decomposed correctly after capture.
