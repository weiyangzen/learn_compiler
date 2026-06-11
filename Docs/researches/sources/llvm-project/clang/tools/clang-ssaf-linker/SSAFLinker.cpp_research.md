# Research: sources/llvm-project/clang/tools/clang-ssaf-linker/SSAFLinker.cpp

Source group: `group-006099-3c360a15bee6`
Grouped report: `Docs/researches/groups/group-006099-3c360a15bee6_research.md`

## `sources/llvm-project/clang/tools/clang-ssaf-linker/SSAFLinker.cpp`
Purpose: SSAF entity linker that merges multiple TU summaries into one LU summary. Important symbols: CLI options (`InputPaths`, `OutputPath`, `Verbose`, `Time`), `LinkerInput`, `validate`, `link`, and `info`; linking uses `EntityLinker` with a link-unit `BuildNamespace`, and optional timers around read/link/write phases. Dependencies: SSAF entity linker, TU summary encoding, namespace/error-builder/tool utils, LLVM timers/path/color/output helpers. Integration role: central aggregation step before SSAF whole-program analysis. Risks/study notes: verbose/timing are orthogonal; per-input errors are wrapped with contextual messages; output link-unit name is derived from the output path stem.
