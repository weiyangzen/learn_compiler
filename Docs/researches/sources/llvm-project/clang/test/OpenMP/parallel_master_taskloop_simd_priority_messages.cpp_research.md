# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_priority_messages.cpp

Source group: `group-005904-69dfa5f98e2d`
Grouped report: `Docs/researches/groups/group-005904-69dfa5f98e2d_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_priority_messages.cpp`
- Purpose: focused diagnostic coverage for the `priority` clause on `parallel master taskloop simd`.
- Structure mirrors the `num_tasks` test: `foo`, `foobool`, `S1`, templated `tmain`, and `main`, with both template and non-template instantiations.
- It validates missing/empty parentheses, malformed expressions, duplicate `priority`, names that are not values, extra trailing tokens, and value constraints. Unlike `num_tasks`, `priority(0)` is accepted while negative values are rejected.
- Integration role: this is a clause-specific Sema contract test for task-priority parsing and integer-value validation before lowering.
- Dependencies are just `-verify` and OpenMP clause parsing; there is no codegen or runtime coverage here.
- Main study note: compare directly with the `num_tasks` file. They share parser structure, but the semantic range differs: `priority` allows zero, `num_tasks` does not.
