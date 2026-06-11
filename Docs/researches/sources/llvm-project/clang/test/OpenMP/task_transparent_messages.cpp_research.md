# Research: sources/llvm-project/clang/test/OpenMP/task_transparent_messages.cpp

Source group: `group-005980-d945de2391bf`
Grouped report: `Docs/researches/groups/group-005980-d945de2391bf_research.md`

## `sources/llvm-project/clang/test/OpenMP/task_transparent_messages.cpp`
- Purpose: versioned diagnostics for OpenMP 6.0 `transparent(...)` on `task` and `taskloop`, including bad identifiers, wrong types, empty/multi-arg forms, and unsupported-version behavior.
- Important configuration: `OMP60` branch expects clause-specific semantic errors; pre-6.0 branches expect unknown-clause plus undeclared-identifier diagnostics.
- Symbols/dependencies: declared `omp_impex_t` and constants `omp_not_impex`, `omp_import`, `omp_export`, `omp_impex`; locals `x`, `ptr`, `arr`, and invalid identifier `omp_not_import`.
- Integration role: guards the front-end parser and semantic checker for the new transparent/impex model.
- Risks/study notes: the typedefs intentionally make the named constants non-integral pointers, so some diagnostics are about expression type rather than enum spelling; keep that distinction in mind.
