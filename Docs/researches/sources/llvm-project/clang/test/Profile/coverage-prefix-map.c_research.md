# Research: sources/llvm-project/clang/test/Profile/coverage-prefix-map.c

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Profile/coverage-prefix-map.c`
Purpose: validates path rewriting in coverage mapping records for absolute paths, relative paths, `-fcoverage-prefix-map`, `-fcoverage-compilation-dir`, and option ordering. Important configuration is the test harness that creates a clean directory and the checks against `@__llvm_coverage_mapping` string payloads. Integration role: driver/frontend path canonicalization contract for coverage artifacts. Risk/study note: ordering semantics matter; later prefix-map flags override earlier ones.
