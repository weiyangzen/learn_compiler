# Research: sources/llvm-project/clang/test/SemaSPIRV/BuiltIns/ids_and_ranges.c

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaSPIRV/BuiltIns/ids_and_ranges.c`
Purpose: checks scalar ID/range query builtins like `num_workgroups`, `workgroup_id`, `global_size`, and subgroup query builtins with zero args. Important symbols: repeated `int* p` invalid pointer cases; no-arg subgroup queries. Dependencies: SPIR-V 32/64 and SYCL/OpenCL device modes. Integration role: locks the frontend-exposed builtin signatures across a large family of execution-model queries. Risks: repetitive but easy to drift if builtin table generation changes. Study notes: first group expects one integer axis argument; subgroup info builtins expect none.
