# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-copyin-copyout-create.c

Source group: `group-005075-d5c2d4e5510d`
Grouped report: `Docs/researches/groups/group-005075-d5c2d4e5510d_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-copyin-copyout-create.c`
- Purpose: regression test for non-`copy` OpenACC data clauses in CIR: `copyin`, `copyout`, and `create`, including modifier handling and teardown differences.
- Important configuration: `RUN` line is identical in style; checks exact CIR op kinds and exit actions.
- Important symbols: `acc_compute`, locals `parmVar`, `localVar1`, `localVar2`, and emitted ops `acc.copyin`, `acc.create`, `acc.copyout`, `acc.delete`.
- Dependencies and integration role: validates clause-to-op selection in CIR lowering. `copyin` lowers to `acc.copyin` plus trailing `acc.delete`; `copyout` lowers to `acc.create` with `dataClause = acc_copyout` plus trailing `acc.copyout`; `create` lowers to `acc.create` plus trailing `acc.delete`.
- Coverage highlights: mixed clauses in one region, multiple constructs (`parallel`, `serial`, `kernels`), and modifier canonicalization across clause families (`capture`, `always`, `readonly`, `zero`).
- Risks: exact attribute placement is part of the contract here, so even harmless metadata reshuffling will fail checks. The test also assumes canonical modifier collapsing such as `always,capture`.
- Study notes: this file is useful for distinguishing lifecycle semantics. In this lowering, `copyin` is “enter then delete,” `copyout` is “create then write back,” and `create` is “create then delete,” with modifiers attached to both enter and exit ops when applicable.
