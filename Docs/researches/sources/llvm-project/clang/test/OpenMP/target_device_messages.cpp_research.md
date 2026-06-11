# Research: sources/llvm-project/clang/test/OpenMP/target_device_messages.cpp

Source group: `group-005922-e0c0a023fe42`
Grouped report: `Docs/researches/groups/group-005922-e0c0a023fe42_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_device_messages.cpp`
- Purpose: negative semantic/parser test for `#pragma omp target device(...)`, with version-split expectations for OpenMP 4.5 vs 5.2.
- Configuration: four `RUN:` lines cover `-fopenmp` and `-fopenmp-simd`, each under `-fopenmp-version=45` and `52`, using `-verify` prefixes `expected`, `omp45`, `omp52`.
- Important symbols: `foo()`, `foobool(int)`, forward-declared `S1`, and `main` carrying malformed clause cases.
- Visible coverage:
  - Parser failures: missing `(`, empty clause, missing `)`, stray tokens.
  - Type/value failures: non-integral expressions (`char *`, `double`), type names (`S1`), undeclared identifiers (`ancestor`, `device_num` under 4.5).
  - Duplicate clause rejection.
  - Versioned semantics for `-1`/`-2`: rejected in 4.5, accepted in 5.2 as `omp_initial_device`/`omp_invalid_device`.
  - 5.2-only modifier grammar checks around `device_num:` / `ancestor`.
- Dependencies/integration: relies on Clang test harness `%clang_cc1` and `-verify` comment matching; exercises OpenMP parser and Sema diagnostics only.
- Risks: highly coupled to exact diagnostic wording and OpenMP-version gating; small parser wording changes will break expectations.
- Study notes: this is a compact reference for how the `device` clause evolved between 4.5 and 5.2, especially special handling of `-1` and `-2`.
