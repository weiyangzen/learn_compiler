# Research: sources/llvm-project/clang/test/Driver/x86-no-gather-no-scatter.cpp

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/x86-no-gather-no-scatter.cpp`
Checks that `-mno-gather` / `/Qgather-` and `-mno-scatter` / `/Qscatter-` become `+prefer-no-gather` and `+prefer-no-scatter`. This is target-feature preference plumbing shared across GNU and CL spellings.
