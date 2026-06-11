# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/routine-bind.c

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/routine-bind.c`
Purpose: C-mode coverage for OpenACC `routine ... bind(...)` lowering, including string binds, identifier binds, and per-`device_type` bind variants. Important symbols: `Func1`..`Func12`, trivial structs `S/U/V`, and checks for `acc.routine` with bound names or symbol references plus device-type annotations. Dependencies/integration: validates pragma parsing, delayed attachment to declarations, and CIR attribute serialization in C mangling mode. Risks/study notes: multi-device bind merging is subtle; this test is a compact map of expected textual encoding for host/nvidia/radeon/multicore combinations.
