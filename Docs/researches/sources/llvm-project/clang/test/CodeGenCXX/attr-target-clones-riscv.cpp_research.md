# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-target-clones-riscv.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-target-clones-riscv.cpp`
- Purpose: exercises RISC-V `target_clones` over increasingly complex extension sets and explicit priorities.
- Important symbols/config: `foo1`..`foo9` generate clone sets and resolvers keyed off `@__riscv_feature_bits`; attributes verify target-feature strings for each clone (`+zbb`, `+zba`, `+v`, `+zvkt`, etc.). `bar()` ensures ordinary calls target the ifunc entrypoints.
- Dependencies/integration: RISC-V feature-bit discovery, clone ordering, and parsing of `arch=...` plus `priority=...` clauses.
- Risks: resolver ordering is the core invariant; a wrong priority policy would still compile but dispatch incorrectly. Good study file for how multifeature supersets and explicit priorities interact.
