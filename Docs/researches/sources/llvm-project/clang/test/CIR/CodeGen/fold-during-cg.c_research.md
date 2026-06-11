# Research: sources/llvm-project/clang/test/CIR/CodeGen/fold-during-cg.c

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/fold-during-cg.c`
Confirms unary integer and floating-point folds happen during code generation, before CIR canonicalization, by checking for `cir.const` instead of `cir.not`, `cir.plus`, or `cir.minus`. The pre-canonicalization dump intentionally tolerates duplicate unused constants; risk is keeping overflow/truncation folding behavior aligned with C semantics and warning-suppressed test assumptions.
