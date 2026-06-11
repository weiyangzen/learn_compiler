# Research: sources/llvm-project/clang/utils/analyzer/projects/box2d/cleanup_run_static_analyzer.sh

Source group: `group-006137-b3ecbf45afc8`
Grouped report: `Docs/researches/groups/group-006137-b3ecbf45afc8_research.md`

## `sources/llvm-project/clang/utils/analyzer/projects/box2d/cleanup_run_static_analyzer.sh`
Removes the local `./build` tree before rerunning analyzer builds. It depends only on `rm`; integration is as a per-project cleanup hook, with the obvious risk of destructive relative-path deletion if run from the wrong directory.
