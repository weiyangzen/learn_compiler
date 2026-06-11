# Research: sources/llvm-project/clang/test/OpenMP/masked_taskloop_simd_num_tasks_messages.cpp

Source group: `group-005879-664a94caebdb`
Grouped report: `Docs/researches/groups/group-005879-664a94caebdb_research.md`

## `sources/llvm-project/clang/test/OpenMP/masked_taskloop_simd_num_tasks_messages.cpp`
Purpose: parser/Sema coverage for the `num_tasks(...)` clause on `masked taskloop simd`. It validates syntax, expression parsing, duplicate-clause rejection, positivity checks, and exclusivity with `grainsize`.
Important symbols/configuration: templated `tmain`, plain `main`, `foobool`, forward-declared `S1`, and paired `-fopenmp` / `-fopenmp-simd` `-verify` runs. Expected diagnostics cover malformed parentheses, non-value names, extra tokens, and zero/negative values.
Dependencies/integration: exercises clause parsing before loop lowering, plus semantic constant/value validation and clause-conflict logic. Template instantiations ensure the same checks work in dependent contexts.
Risks/study notes: mostly grammar-driven; message churn or clause-conflict wording changes will break it. It is a narrow clause-focused companion to broader taskloop tests.
