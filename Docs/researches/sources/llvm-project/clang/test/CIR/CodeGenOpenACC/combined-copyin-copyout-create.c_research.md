# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/combined-copyin-copyout-create.c

Source group: `group-005070-771707a6b92c`
Grouped report: `Docs/researches/groups/group-005070-771707a6b92c_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/combined-copyin-copyout-create.c`
- Purpose: covers combined construct lowering for `copyin`, `copyout`, and `create` clauses, including cleanup semantics and modifier propagation.
- Important symbols/configuration: `acc_combined(int parmVar)` exercises `parallel/serial/kernels loop` with mixed `copyin`, `copyout`, `create`, and modifier lists such as `capture`, `always`, `readonly`, and `zero`.
- Dependencies: ACC data ops `acc.copyin`, `acc.create`, `acc.copyout`, `acc.delete`; combined region ops `acc.parallel/serial/kernels`; CIR allocas/stores; data-clause modifier attributes.
- Integration role: validates the non-`copy` data-clause lowering contract, especially that `copyout` is represented as `acc.create` before the region plus `acc.copyout` after, while `copyin`/`create` are finalized with `acc.delete`.
- Risks: modifier normalization is encoded into exact attribute strings, so reordering/canonicalization changes will break checks; cleanup ordering is part of the asserted ABI-like behavior but may be refactored internally.
- Study notes: this file makes the clause implementation strategy explicit: `copyin` allocates and later deletes device storage, `copyout` creates device storage without host copy-in, and `create` is create-plus-delete with no host transfer unless encoded by another clause.
