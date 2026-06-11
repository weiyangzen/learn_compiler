# Research: sources/llvm-project/clang/test/Sema/swift-call-conv.c

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/swift-call-conv.c`
- Purpose: verifies target gating for `__swiftcall__` and `__swiftasynccall__`.
- Important symbols/configuration: `__has_extension(swiftcc)` / `swiftasynccc` branches switch between no-diagnostics and unsupported-target warnings for `f` and `g`.
- Dependencies/integration: multiple Windows targets plus unsupported `riscv32`; exercises attribute support queries and calling-convention validation.
- Risks/study notes: this is mostly feature-matrix coverage; if a target gains or loses support, expected branches must be updated.
