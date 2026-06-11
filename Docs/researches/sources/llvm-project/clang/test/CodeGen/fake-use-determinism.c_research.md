# Research: sources/llvm-project/clang/test/CodeGen/fake-use-determinism.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/fake-use-determinism.c`
Purpose: checks deterministic ordering of multiple `llvm.fake.use` calls. `foo(int i, int j, int k)` loops on `l` and the test asserts the order `k`, `j`, `i`; study note is stability matters for reproducible IR/tests.
