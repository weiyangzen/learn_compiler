# Research: sources/llvm-project/clang/test/Profile/c-indirect-call.c

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Profile/c-indirect-call.c`
Purpose: verifies value profiling instrumentation for indirect calls in C, including ABI-sensitive parameter extension on `s390x`. Important symbols are global function pointer `foo`, `main`, and declaration shape of `__llvm_profile_instrument_target(i64, ptr, i32[ zeroext])`. Integration role: checks target ABI affects runtime hook signature while preserving instrumentation ordering. Risk/study note: useful for spotting calling-convention mismatches in profiling runtime interfaces.
