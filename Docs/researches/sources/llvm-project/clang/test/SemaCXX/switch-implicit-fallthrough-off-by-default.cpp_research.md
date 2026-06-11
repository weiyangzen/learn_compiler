# Research: sources/llvm-project/clang/test/SemaCXX/switch-implicit-fallthrough-off-by-default.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/switch-implicit-fallthrough-off-by-default.cpp`
Purpose: confirms fallthrough diagnostics are emitted only when the warning is enabled, and that reachable annotation use is accepted. Important symbols: macro `UNREACHABLE` controlling path reachability and single `[[fallthrough]]` statement. Dependencies/integration: dual RUN lines toggle `-Wimplicit-fallthrough`; the annotation is only semantically checked in the enabled run. Risks/study notes: tiny policy test for warning default state.
