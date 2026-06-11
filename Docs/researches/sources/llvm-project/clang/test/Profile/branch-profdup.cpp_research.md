# Research: sources/llvm-project/clang/test/Profile/branch-profdup.cpp

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Profile/branch-profdup.cpp`
Purpose: ensures logical-operator RHS profiling does not duplicate side-effectful RHS evaluation. Important symbols are `test1`..`test8` plus external callees `fvalN`; each uses `CHECK-COUNT-1`/`CHECK-NOT` to assert only one call appears in IR. Integration role: guards correctness of profile instrumentation around short-circuit codegen. Risk/study note: this is about semantic preservation, not only counter placement.
