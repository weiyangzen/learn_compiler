# Research: sources/llvm-project/clang/test/CoverageMapping/header.cpp

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/header.cpp`
- Purpose: Tests coverage mappings for header-defined inline/static functions and limited-coverage filtering.
- Important symbols/config: includes `Inputs/header1.h`; `main()` calls `func` and `static_func`; `static_func2` remains unused and is filtered in limited mode.
- Dependencies/integration/risk: Important for header coverage policy. Study note: compare normal mode versus `-limited-coverage-experimental=true`.
