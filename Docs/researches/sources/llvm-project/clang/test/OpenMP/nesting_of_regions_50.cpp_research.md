# Research: sources/llvm-project/clang/test/OpenMP/nesting_of_regions_50.cpp

Source group: `group-005882-187eb2fa08b6`
Grouped report: `Docs/researches/groups/group-005882-187eb2fa08b6_research.md`

## `sources/llvm-project/clang/test/OpenMP/nesting_of_regions_50.cpp`
- Purpose: same wrapper pattern for OpenMP 5.0 nesting rules.
- Important symbols/config: runs once with `-fno-openmp-extensions` and once with `-fopenmp-extensions`, switching verify prefixes to `expected,omp50,omp`.
- Dependencies/integration/risk: integration harness for shared nesting tests; real semantics live in the included input, not shown here.
