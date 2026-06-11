# Research: sources/llvm-project/clang/utils/analyzer/projects/faiss/run_static_analyzer.cmd

Source group: `group-006137-b3ecbf45afc8`
Grouped report: `Docs/researches/groups/group-006137-b3ecbf45afc8_research.md`

## `sources/llvm-project/clang/utils/analyzer/projects/faiss/run_static_analyzer.cmd`
Runs `./configure --without-cuda` followed by `make`. The visible project-specific knob is disabling CUDA, likely to keep the analyzer workload CPU-only and simpler to build.
