# Research: sources/llvm-project/clang/test/Sema/incompatible-function-pointer-types-extinfo.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/incompatible-function-pointer-types-extinfo.c`
Purpose: tests function pointer incompatibility when only extended function type info differs, such as `noreturn`, `noescape`, and `cfi_unchecked_callee`. Important symbols/config: cases `fp1*`..`fp3*`, prototype vs no-prototype assignments, and C23-specific `proto` verification label; integration role is precise function-type comparison coverage beyond plain parameter/return types; risk/study note: it encodes which C prototype differences are still tolerated separately from ext-info differences.
