# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/data-copy-copyin-copyout-create.c

Source group: `group-005081-a5c6a77d689e`
Grouped report: `Docs/researches/groups/group-005081-a5c6a77d689e_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/data-copy-copyin-copyout-create.c`
- Purpose: checks CIR lowering of OpenACC `data` clauses for `copy`, `copyin`, `copyout`, `create`, and `no_create` on scalar locals/parameters.
- Important symbols/configuration: `acc_data(int parmVar)`, local `localVar1`, and `FileCheck` expectations for `acc.copyin`, `acc.create`, `acc.nocreate`, surrounding `acc.data`, and matching teardown ops (`acc.copyout` or `acc.delete`).
- Coverage: verifies both separate and comma-separated clause lists preserve operand ordering, and that `copy` lowers to `copyin` on entry plus `copyout` on exit, while `copyin/create/no_create` end in `delete` and `copyout` enters with `create`.
- Modifier handling: exercises modifier packing for `capture`, `always`, `readonly`, `zero`, `alwaysin`, and `alwaysout`, checking that unsupported textual variants normalize into the emitted `#acc<data_clause_modifier ...>` attribute set.
- Integration role: validates clause-to-op mapping in CIR OpenACC codegen for the basic data environment path, including attribute emission like `dataClause = #acc<data_clause ...>` and `name = "..."`
- Risks/study notes: the test is mostly structural and does not check runtime semantics; ordering of exit operations is significant and intentionally reversed relative to entry allocation order.
