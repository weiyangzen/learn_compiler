# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-async-clause.c

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-async-clause.c`
Purpose: semantic checks for `async` on data constructs in C. `Test` covers legal use on `data`/`enter data`/`exit data`, invalid use on `host_data`, integer-type failures, bad argument syntax, duplicate-clause rejection, and same-device-type-region duplicate tracking. Integration role: defines async’s construct applicability and multiplicity outside compute constructs. Risk: device-type-region duplicate logic here should stay aligned with compute-clause handling.
