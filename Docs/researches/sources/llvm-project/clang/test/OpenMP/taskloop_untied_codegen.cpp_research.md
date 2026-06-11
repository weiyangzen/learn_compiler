# Research: sources/llvm-project/clang/test/OpenMP/taskloop_untied_codegen.cpp

Source group: `group-005984-0967e645b06a`
Grouped report: `Docs/researches/groups/group-005984-0967e645b06a_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskloop_untied_codegen.cpp`
- Purpose: codegen check for an `untied` OpenMP task wrapping a C++11 range-for over a local array.
- Important symbols/config: `taskloop_untied()` allocates `float work[100]`, then uses `#pragma omp task untied` before `for (auto cb : work)`; `CHECK` validates task allocation, capture copying of the array into task privates, and submission via `__kmpc_omp_task`.
- Integration/risk/study notes: despite the filename, the visible directive is `task`, not `taskloop`; this makes it useful as a capture/layout regression for outlined tasks with range-based for lowering rather than taskloop-specific scheduling.
