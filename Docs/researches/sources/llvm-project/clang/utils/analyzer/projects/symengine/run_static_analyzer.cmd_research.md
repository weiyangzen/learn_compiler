# Research: sources/llvm-project/clang/utils/analyzer/projects/symengine/run_static_analyzer.cmd

Source group: `group-006137-b3ecbf45afc8`
Grouped report: `Docs/researches/groups/group-006137-b3ecbf45afc8_research.md`

## `sources/llvm-project/clang/utils/analyzer/projects/symengine/run_static_analyzer.cmd`
CMake Debug/Ninja build with `-DWITH_COTIRE=OFF`. That flag is the important configuration detail; it disables SymEngine’s unity/PCH-style acceleration feature, likely improving compatibility with analyzer runs.
