# Research: sources/llvm-project/clang/test/SemaOpenACC/compute-construct-num_gangs-clause.c

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-num_gangs-clause.c`
Purpose: semantic tests for `num_gangs` in C, including argument-count limits, duplicate detection, and interaction with `device_type` regions and `reduction`. `Test` and `no_dupes_since_last_device_type` cover directive legality (`parallel`/`kernels` only), integer-type checking, max arity differences (1 for `kernels`, 3 for `parallel`), and device-type overlap conflicts. Integration role: defines one of the more complex clause-combination rules in OpenACC Sema. Risk: region-scoped duplicate tracking is subtle and easy to break.
