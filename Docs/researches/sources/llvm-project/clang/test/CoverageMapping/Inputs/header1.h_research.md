# Research: sources/llvm-project/clang/test/CoverageMapping/Inputs/header1.h

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/Inputs/header1.h`
- Purpose: Header used to test coverage mappings for inline and static functions defined in headers.
- Important symbols/config: `func`, `static_func`, `static_func2`; duplicated control-flow bodies allow comparison of used versus unused header functions.
- Dependencies/integration/risk: Important for limited-coverage behavior and header-defined symbol handling.
