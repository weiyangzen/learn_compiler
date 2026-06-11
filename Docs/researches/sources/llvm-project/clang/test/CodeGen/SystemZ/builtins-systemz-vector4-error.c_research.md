# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector4-error.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector4-error.c`
Purpose: Negative sema coverage for z16 NNP-assist/vector4 builtins. Important symbols are `test_nnp_assist` and the immediate-controlled builtins `vclfnhs`, `vclfnls`, `vcrnfs`, `vcfn`, `vcnf`. Integration role is to enforce their constant-range requirements before IR generation. Risk/study note: it documents that these controls share a `0..15` style immediate space.
