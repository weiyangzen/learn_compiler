# Research: sources/llvm-project/clang/test/Index/keep-going-template-instantiations.cpp

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/keep-going-template-instantiations.cpp`
Keep-going regression combining a missing include with a later external template-instantiation header. The only visible check is that `error: expected class name` must not appear when indexing under `CINDEXTEST_KEEP_GOING=1`. Dependencies are external and not visible, so the actionable note is that this is a cascade-prevention diagnostic test.
