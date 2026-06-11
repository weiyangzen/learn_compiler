# Research: sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_simd_priority_messages.cpp

Source group: `group-005898-8b8437db78ed`
Grouped report: `Docs/researches/groups/group-005898-8b8437db78ed_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_simd_priority_messages.cpp`
- Purpose: diagnostics for `priority(...)`.
- Important symbols: `tmain<T,S>`, `foobool`, `S1`, and `main`.
- Configuration: `-verify`, `-ferror-limit 100`, both modes.
- Dependencies/integration: checks parsing, duplicate `priority` rejection, invalid type-name use, and the non-negative integer rule (`0` allowed, `-1` rejected).
- Risks: mostly parser wording and expression-type wording sensitivity.
- Study notes: contrasts with `grainsize`/`num_tasks`; `priority` permits zero but not negative values.
