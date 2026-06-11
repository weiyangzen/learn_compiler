# Research: sources/llvm-project/clang/test/Sema/attr-lifetimebound.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-lifetimebound.c`
Purpose: simple functional test that `lifetimebound` affects return-lifetime diagnostics in C99. `f` annotates its parameter, and `g` returns `f(&i)` to trigger the stack-address warning. Integration role: confirms the attribute feeds existing lifetime analysis rather than only parsing. Study note: the example is intentionally tiny because the behavior under test is the downstream warning.
