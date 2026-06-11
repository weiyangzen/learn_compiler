# Research: sources/llvm-project/clang/test/CoverageMapping/decomposition.cpp

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/decomposition.cpp`
- Purpose: Tests structured binding coverage around a conditional expression choosing between arrays.
- Important symbols/config: `auto [x, y, z] = i > 0 ? a : b;`.
- Dependencies/integration/risk: Structured binding plus conditional operator is a modern AST shape that must still map cleanly.
