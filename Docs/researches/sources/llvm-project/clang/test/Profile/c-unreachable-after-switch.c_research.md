# Research: sources/llvm-project/clang/test/Profile/c-unreachable-after-switch.c

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Profile/c-unreachable-after-switch.c`
Purpose: regression test that profiling does not emit a counter for code made unreachable after a `switch` with immediate `return`. Important symbol is `foo`; `CHECK-NOT` guards against an extra store into `@__profc_foo`. Integration role: prevents crashes in later passes like `GlobalDCE`. Study note: small but specifically about unreachable counter suppression.
