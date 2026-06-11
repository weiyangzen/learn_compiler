# Research: sources/llvm-project/clang/test/CodeGen/target-features-error-3.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/target-features-error-3.c`
Purpose: checks `flatten` does not suppress target-feature safety checks. `foo` requires `sse4.1`; `bar` is `flatten` and should still error because flattening would force an unsupported call/inlining context. Risk is flatten bypassing feature compatibility rules.
