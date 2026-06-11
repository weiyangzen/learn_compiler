# Research: sources/llvm-project/clang/test/CIR/CodeGen/unreachable-cycle.c

Source group: `group-005063-61bc7b1df8ea`
Grouped report: `Docs/researches/groups/group-005063-61bc7b1df8ea_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/unreachable-cycle.c`
Purpose: regression test ensuring unreachable cyclic CFG fragments are still lowered safely to LLVM.

Important symbols/configuration: `extern int x;`, `void g(void);`, function `f` with `goto end;`, label `lab:`, and dead `if (x) g();`. CIR checks presence of `cir.goto`, `cir.label`, and a surviving `cir.get_global @x`.

Dependencies/integration: the comment says the unreachable `g()` path must still be converted during CIR-to-LLVM lowering to avoid verifier errors. LLVM/OGCG both show a remaining load from `@x`, confirming dead-but-represented code is not mishandled.

Risks/study notes: this is about CFG robustness, not optimization quality. When studying CIR lowering, it marks a class of bugs where “unreachable” regions still need structurally valid IR.
