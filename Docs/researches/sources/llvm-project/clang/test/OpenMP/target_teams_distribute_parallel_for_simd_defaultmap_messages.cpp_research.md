# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_defaultmap_messages.cpp

Source group: `group-005956-1026cdb795fb`
Grouped report: `Docs/researches/groups/group-005956-1026cdb795fb_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_defaultmap_messages.cpp`
- Purpose: diagnostics coverage for `defaultmap(...)` syntax and allowed modifier/category combinations across OpenMP 4.5, 5.0, 5.1, and 5.2.
- Important symbols: `foo()`, local loop index `i`, and template `tmain<T,S,N,ST>` mirror the non-template `main()` coverage so both dependent and non-dependent contexts are exercised.
- Configuration: multiple `RUN:` lines use `-verify=` groups (`expected`, `omp45`, `omp5`, `omp5x`, `omp51`, `omp52`) to encode version-specific acceptance and diagnostic text.
- Diagnostic surface: missing parentheses, empty clauses, missing `:`, wrong keyword order, malformed `defaultmap(tofrom scalar)`, invalid category names, and the expanding accepted category set (`scalar`, `aggregate`, `pointer`, later `all`) plus modifier set (`present` in newer modes).
- Dependencies/integration: pure semantic/parser test for OpenMP version evolution; no codegen. It documents Clang’s compatibility rules directly in annotations.
- Risks: very sensitive to spec-version policy changes and diagnostic wording. Because several `-verify` groups overlap on the same line, even small parser recovery changes can cascade.
- Study notes: this is effectively a compact compatibility matrix for `defaultmap` on the directive. The version-tagged verify groups are the key thing to read, more than the tiny executable code.
