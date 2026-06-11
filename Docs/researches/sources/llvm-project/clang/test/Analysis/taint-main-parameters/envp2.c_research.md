# Research: sources/llvm-project/clang/test/Analysis/taint-main-parameters/envp2.c

Source group: `group-005048-01612712b5eb`
Grouped report: `Docs/researches/groups/group-005048-01612712b5eb_research.md`

## `sources/llvm-project/clang/test/Analysis/taint-main-parameters/envp2.c`
Purpose: same as `envp.c` but with `char **argv, char **envp` syntax to ensure alternate pointer declarators are recognized. The behavior and expected notes mirror the previous file. Integration role: guards parsing/signature matching rather than taint semantics. Study note: it confirms the seeding logic is based on semantic signature, not textual spelling.
