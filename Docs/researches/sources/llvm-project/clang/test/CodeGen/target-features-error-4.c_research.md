# Research: sources/llvm-project/clang/test/CodeGen/target-features-error-4.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/target-features-error-4.c`
Purpose: variant of the previous test where the caller explicitly disables `sse4.1` via `target("no-sse4.1")`. `bar` calling `foo` must still diagnose under `flatten`. Risk is negative target attributes not being incorporated into compatibility checks.
