# Research: sources/llvm-project/clang/utils/analyzer/projects/zstd/run_static_analyzer.cmd

Source group: `group-006137-b3ecbf45afc8`
Grouped report: `Docs/researches/groups/group-006137-b3ecbf45afc8_research.md`

## `sources/llvm-project/clang/utils/analyzer/projects/zstd/run_static_analyzer.cmd`
Configures from `./build/cmake` into `build_analyzer` and builds it. The key integration detail is that Zstd’s CMake entry point is nested and analyzer output is intentionally segregated.
