# Research: sources/llvm-project/clang/test/OpenMP/openmp_attribute_compat.cpp

Source group: `group-005892-9be7ac88ad59`
Grouped report: `Docs/researches/groups/group-005892-9be7ac88ad59_research.md`

## `sources/llvm-project/clang/test/OpenMP/openmp_attribute_compat.cpp`
- Purpose: compatibility warning coverage for `[[omp::directive(...)]]` syntax before OpenMP 5.1.
- Key configuration: runs with `-Wpre-openmp-51-compat`, OpenMP 5.0, and several warning-control combinations; also compiled as C2x.
- Important symbols: `[[omp::directive(threadprivate(x))]];` is the single trigger.
- Dependencies/integration: validates warning group routing between compatibility and extension diagnostics.
- Risks/study notes: useful to distinguish “extension accepted” from “warning suppressed by flag”.
