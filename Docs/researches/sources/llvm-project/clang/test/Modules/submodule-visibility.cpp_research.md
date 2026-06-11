# Research: sources/llvm-project/clang/test/Modules/submodule-visibility.cpp

Source group: `group-005841-138995ee7dca`
Grouped report: `Docs/researches/groups/group-005841-138995ee7dca_research.md`

## `sources/llvm-project/clang/test/Modules/submodule-visibility.cpp`
- Purpose: regression test for submodule visibility, especially how `-fmodules-local-submodule-visibility`, `-fmodule-name`, explicit PCM loading, and textual inclusion affect name leakage and required includes.
- Important symbols/configuration: compile matrix is driven by `ALLOW_NAME_LEAKAGE`, `IMPORT`, and `ALLOW_TEXTUAL_NAME_LEAKAGE`; semantic probes are `n`, `m`, macros `A`/`B`, `b_template<int>()`, and `name_for_linkage`.
- Dependencies/integration: depends on `a.h`, `b.h`, and the `Inputs/submodule-visibility/module.modulemap`; also exercises driver forwarding through `%clang` and explicit module build/load via `%t/other.pcm`.
- Risks/study notes: this file is mostly about diagnostic correctness and visibility bookkeeping, including the subtle case where `-fmodule-name=x` causes textual inclusion but should still enforce submodule visibility rules.
