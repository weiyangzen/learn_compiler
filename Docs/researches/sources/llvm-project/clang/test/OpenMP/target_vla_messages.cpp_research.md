# Research: sources/llvm-project/clang/test/OpenMP/target_vla_messages.cpp

Source group: `group-005979-03a9cd4df681`
Grouped report: `Docs/researches/groups/group-005979-03a9cd4df681_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_vla_messages.cpp`
- **Purpose:** semantic regression test for OpenMP target/device handling of variable-length arrays, contrasting PowerPC targets that allow VLAs with NVPTX targets that reject them.
- **Important symbols/config:** `NO_VLA` gates expected diagnostics; `#pragma omp declare target`, `#pragma omp target`, and `teams/parallel/for reduction` cases cover plain VLAs, VLA-backed array sections, and template instantiation via `target_template<long>`.
- **Dependencies/integration:** driven by `-verify` comments plus paired host/device cc1 invocations using `-fopenmp-host-ir-file-path`; exercises both `-fopenmp` and `-fopenmp-simd`.
- **Risks/study notes:** coverage is diagnostic-oriented, not behavioral; it is sensitive to exact wording like “variable length arrays are not supported for the current target” and reduction-specific failure messages.
