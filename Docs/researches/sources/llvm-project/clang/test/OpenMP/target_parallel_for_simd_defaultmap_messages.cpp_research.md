# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_defaultmap_messages.cpp

Source group: `group-005935-7046df0a23c3`
Grouped report: `Docs/researches/groups/group-005935-7046df0a23c3_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_defaultmap_messages.cpp`
Purpose: negative test for `defaultmap(...)` parsing across OpenMP 4.5, 5.0, 5.1, and 5.2.

Important symbols/configuration:
- `verify=` prefixes (`expected`, `omp45`, `omp5`, `omp51`, `omp52`, `omp5x`) encode spec-version-specific diagnostics.
- Tests missing parens, missing modifier/type separator `:`, malformed combinations, and accepted keywords changing by version (`present`, `all`).
- Template `tmain` duplicates coverage in dependent context; `main` covers non-template behavior.

Dependencies/integration role:
- Targets Clang’s versioned clause parser for `defaultmap`.
- Confirms backward-compatibility diagnostics, including OpenMP 4.5’s scalar-only behavior.

Risks:
- This is heavily spec-text-coupled; small diagnostic wording or accepted-keyword changes will ripple across many lines.
- Mixed-version expectations increase maintenance cost.

Study notes:
- Good single-file map of how `defaultmap` grammar evolved across OpenMP releases.
