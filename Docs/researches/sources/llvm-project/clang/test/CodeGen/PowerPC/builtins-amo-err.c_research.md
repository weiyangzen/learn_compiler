# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-amo-err.c

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-amo-err.c`
Purpose: negative test for PowerPC AMO builtins on AIX; important symbols are the `__builtin_amo_*` load/store/conditional/compare-exchange families, with diagnostics for “64-bit targets only” on 32-bit AIX and immediate-range validation on 64-bit builds; integration role is frontend builtin argument checking before IR generation; risk/study note: this is especially ABI-sensitive because accepted immediates are part of the user-visible contract.
