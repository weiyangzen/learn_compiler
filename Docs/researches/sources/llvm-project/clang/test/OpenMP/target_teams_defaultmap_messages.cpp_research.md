# Research: sources/llvm-project/clang/test/OpenMP/target_teams_defaultmap_messages.cpp

Source group: `group-005943-e7e3cfb61947`
Grouped report: `Docs/researches/groups/group-005943-e7e3cfb61947_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_defaultmap_messages.cpp`
- Purpose: diagnostics test for `defaultmap(...)` parsing across OpenMP 4.5, 5.0, 5.1, and 5.2 on `target teams`.
- Important configuration: four versioned RUN sets use different verify prefixes (`expected`, `omp45`, `omp5`, `omp51`, `omp52`) to encode evolving accepted keywords and error text.
- Important symbols: templated `tmain` and non-template `main` duplicate the same malformed clause patterns so both dependent and non-dependent contexts are covered.
- Clause coverage: invalid empty/malformed forms, missing `:`, missing map category, invalid ordering of modifier/category, and version-specific acceptance of categories like `all` and modifiers like `present`.
- Dependencies/integration: validates parser and semantic tables for `defaultmap` grammar evolution; template instantiation ensures diagnostics remain correct when expressions are dependent.
- Risks: very brittle to spec-driven wording changes and grammar updates; duplicated blocks make maintenance noisy but improve coverage symmetry.
- Study notes: useful as a compact map of how `defaultmap` syntax changed from 4.5’s narrow `tofrom:scalar` expectations to the richer 5.x forms.
