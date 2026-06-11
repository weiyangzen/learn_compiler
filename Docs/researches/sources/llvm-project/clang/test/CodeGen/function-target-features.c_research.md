# Research: sources/llvm-project/clang/test/CodeGen/function-target-features.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/function-target-features.c`
Purpose: ensures function-level `target-cpu` and `target-features` attributes reflect explicit cc1 target flags. The only symbol is `foo`, while multiple run lines vary CPUs and features (`+avx`, `+avx512*`, `-avx`, `+soft-float`). Dependencies are target feature canonicalization and IR attribute emission across x86, SPARC, ARM, and MIPS triples. Integration role is backend selection correctness; risk is emitting spurious CPU attrs or dropping negative features.
