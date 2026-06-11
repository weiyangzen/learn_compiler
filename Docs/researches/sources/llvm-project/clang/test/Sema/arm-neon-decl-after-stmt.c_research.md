# Research: sources/llvm-project/clang/test/Sema/arm-neon-decl-after-stmt.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arm-neon-decl-after-stmt.c`
Regression for declaration-after-statement warnings with NEON headers. `x()` simply returns `vshrq_n_u8(a, 8)` and the file asserts no spurious `-Wdeclaration-after-statement` diagnostics from header expansion. Integration is warning hygiene around intrinsic headers.
