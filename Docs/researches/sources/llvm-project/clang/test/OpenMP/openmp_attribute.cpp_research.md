# Research: sources/llvm-project/clang/test/OpenMP/openmp_attribute.cpp

Source group: `group-005892-9be7ac88ad59`
Grouped report: `Docs/researches/groups/group-005892-9be7ac88ad59_research.md`

## `sources/llvm-project/clang/test/OpenMP/openmp_attribute.cpp`
- Purpose: verifies `__has_cpp_attribute` / `__has_c_attribute` reporting for OpenMP 5.1-style attributes when OpenMP is enabled vs disabled.
- Key configuration: same source compiled as C++ and C2x, with `SUPPORTED` toggled by RUN lines.
- Important symbols: probes `omp::sequence`, `omp::directive`, and `omp::totally_bogus`.
- Dependencies/integration: front-end feature-query support only.
- Risks/study notes: this is a pure capability-advertisement test; it does not validate actual attribute parsing or semantics.
