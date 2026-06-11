# Research: sources/llvm-project/clang/test/CodeGen/fake-use-landingpad.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/fake-use-landingpad.c`
Purpose: ensures fake-use insertion does not force EH landingpads when exceptions are enabled. `foo(int)` only calls `bar(a)`; risk is treating `llvm.fake.use` as throwing or EH-relevant.
