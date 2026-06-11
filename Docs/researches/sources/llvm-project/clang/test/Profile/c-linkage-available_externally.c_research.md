# Research: sources/llvm-project/clang/test/Profile/c-linkage-available_externally.c

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Profile/c-linkage-available_externally.c`
Purpose: ensures profile counters/data for `available_externally`/inline functions survive and use expected linkonce ODR linkage. Important symbols are `foo`, `@__profc_foo`, `@__profd_foo`, and optionally `@__profbm_foo` under `-fcoverage-mcdc`. Integration role: guards optimization/linkage interactions that could drop profiling data too early. Study note: this is specifically about symbol linkage and section placement, not runtime counts.
