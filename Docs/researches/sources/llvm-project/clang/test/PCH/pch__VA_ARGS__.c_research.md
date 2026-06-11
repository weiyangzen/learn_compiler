# Research: sources/llvm-project/clang/test/PCH/pch__VA_ARGS__.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/pch__VA_ARGS__.c`
Purpose: regression test ensuring `__VA_ARGS__` usage in a macro defined in source and compiled with a header PCH does not trigger bogus warnings. The only symbol is `mylog(...)` expanding to `printf(__VA_ARGS__)`; `FileCheck` asserts absence of a specific diagnostic. Risk is token classification corruption when loading PCH first.
