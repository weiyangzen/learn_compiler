# Research: sources/llvm-project/clang/test/Profile/c-avoid-direct-call.c

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Profile/c-avoid-direct-call.c`
Purpose: verifies value profiling does not instrument a plain direct call target. Important symbol is `main`; `CHECK-NOT` asserts no `__llvm_profile_instrument_target` around `foo(21)`. Dependencies/integration: uses `-enable-value-profiling` and LLVM IR inspection. Study note: complements indirect-call tests by defining the non-instrumented baseline.
