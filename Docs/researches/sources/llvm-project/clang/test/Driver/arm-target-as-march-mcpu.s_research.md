# Research: sources/llvm-project/clang/test/Driver/arm-target-as-march-mcpu.s

Source group: `group-005805-ac50b339b52f`
Grouped report: `Docs/researches/groups/group-005805-ac50b339b52f_research.md`

## `sources/llvm-project/clang/test/Driver/arm-target-as-march-mcpu.s`
Purpose: documents precedence rules between compiler and assembler `-march`/`-mcpu` on assembler vs non-assembler inputs, including last-flag-wins behavior and canonicalization. Integration role: valuable study guide for option ownership across cc1 vs cc1as; risk is that this encodes subtle precedence policy rather than mere syntax.
