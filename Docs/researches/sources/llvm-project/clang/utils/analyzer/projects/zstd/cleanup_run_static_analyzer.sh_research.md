# Research: sources/llvm-project/clang/utils/analyzer/projects/zstd/cleanup_run_static_analyzer.sh

Source group: `group-006137-b3ecbf45afc8`
Grouped report: `Docs/researches/groups/group-006137-b3ecbf45afc8_research.md`

## `sources/llvm-project/clang/utils/analyzer/projects/zstd/cleanup_run_static_analyzer.sh`
Deletes `./build_analyzer`, not the project’s default build dir. That naming isolates analyzer builds from normal project builds.
