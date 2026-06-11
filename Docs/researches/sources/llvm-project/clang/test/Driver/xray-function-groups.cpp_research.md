# Research: sources/llvm-project/clang/test/Driver/xray-function-groups.cpp

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/xray-function-groups.cpp`
Checks XRay grouped instrumentation options: `-fxray-function-groups=N` always passes through, while `-fxray-selected-function-group=` only appears when explicitly set nonzero. This is frontend flag plumbing for selective instrumentation partitioning.
