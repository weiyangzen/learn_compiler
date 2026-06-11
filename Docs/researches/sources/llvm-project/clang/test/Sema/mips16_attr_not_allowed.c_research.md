# Research: sources/llvm-project/clang/test/Sema/mips16_attr_not_allowed.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/mips16_attr_not_allowed.c`
- Purpose: verifies non-MIPS targets treat `mips16` / `nomips16` as unknown attributes.
- Key config: x86_64 triple, `expected-warning` for ignored attributes.
- Integration/risk/study: confirms target gating occurs before semantic acceptance.
