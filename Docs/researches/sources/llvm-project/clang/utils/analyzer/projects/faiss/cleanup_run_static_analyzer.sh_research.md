# Research: sources/llvm-project/clang/utils/analyzer/projects/faiss/cleanup_run_static_analyzer.sh

Source group: `group-006137-b3ecbf45afc8`
Grouped report: `Docs/researches/groups/group-006137-b3ecbf45afc8_research.md`

## `sources/llvm-project/clang/utils/analyzer/projects/faiss/cleanup_run_static_analyzer.sh`
Invokes `make clean` rather than deleting a directory, matching an in-tree make-based build. Integration role is the same project reset hook; risk is dependence on project Makefile semantics.
