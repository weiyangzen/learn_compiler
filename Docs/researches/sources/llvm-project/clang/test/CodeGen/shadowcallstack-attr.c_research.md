# Research: sources/llvm-project/clang/test/CodeGen/shadowcallstack-attr.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/shadowcallstack-attr.c`
Purpose: checks `-fsanitize=shadow-call-stack` attribute emission and opt-out paths. `foo` should carry the `shadowcallstack` function attribute unless excluded via `no_sanitize("shadow-call-stack")` (`ATTR`) or via an ignorelist entry `fun:foo`; runs cover x86_64 and riscv32/64. Integration role is sanitizer attribute plumbing; risk is ignorelist mismatches or attribute leakage onto excluded functions.
