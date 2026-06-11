# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector4.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector4.c`
Purpose: Positive z16 builtin coverage for NNP-assist/vector4 operations. Important symbols are the same builtin families as the error file, with checks mapping them to `llvm.s390.vclfnhs`, `vclfnls`, `vcrnfs`, `vcfn`, and `vcnf`. Integration role is to prove frontend exposure of these z16 features and their LLVM intrinsic linkage. Risk/study note: the printed checks for `vcfn`/`vcnf` are sparse and mainly validate call presence, not deeper semantics.
