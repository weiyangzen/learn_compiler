# Research: sources/llvm-project/clang/test/CoverageMapping/branch-templates.cpp

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/branch-templates.cpp`
- Purpose: Confirms branch coverage is emitted for each instantiated function template.
- Important symbols/config: `func<T>(T x)` with simple `if(x)`; instantiated for `int`, `bool`, `float`.
- Dependencies/integration/risk: Template instantiation coverage identity is the key behavior.
