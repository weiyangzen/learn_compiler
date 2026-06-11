# Research: sources/llvm-project/clang/test/CodeGen/stack-protector.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/stack-protector.c`
Purpose: covers function-level SSP attribute selection (`ssp`, `sspstrong`, `sspreq`) and interaction with SafeStack. `test1` has a VLA and should pick up the TU-selected protector level; `test2` uses `no_stack_protector` and should only keep `safestack` when that sanitizer is enabled. Risk is incorrect attr composition or failure to honor per-function opt-out.
