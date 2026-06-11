# Research: sources/llvm-project/clang/test/OpenMP/masked_taskloop_simd_priority_messages.cpp

Source group: `group-005879-664a94caebdb`
Grouped report: `Docs/researches/groups/group-005879-664a94caebdb_research.md`

## `sources/llvm-project/clang/test/OpenMP/masked_taskloop_simd_priority_messages.cpp`
Purpose: validates `priority(...)` handling for `masked taskloop simd`, covering syntax, duplicate-clause errors, and non-negative integer requirements. Unlike `num_tasks`, zero is allowed and explicitly covered.
Important symbols/configuration: `tmain`, `main`, `foobool`, `S1`, and `-verify` runs under both OpenMP frontends. Tests malformed clause tokens, non-value type names, extra trailing tokens, and `priority(-1)` rejection.
Dependencies/integration: targets OpenMP clause parser plus semantic type/value checking for task priority expressions. It also confirms consistent behavior in template and non-template code.
Risks/study notes: low algorithmic complexity but high sensitivity to exact diagnostic text. Good reference when changing clause parsing shared between `task`, `taskloop`, and masked-taskloop variants.
