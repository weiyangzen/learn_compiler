# Research: sources/llvm-project/clang/test/Modules/declare-use-private-textual.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/declare-use-private-textual.cpp`
Purpose: strict-decluse regression using private/public textual headers and simulated build-system module maps. Role: ensures direct dependencies are enforced differently for public and private modules, including indirect and non-module headers. Risk/study notes: comments model Bazel-style public/private deps and explain expected failures well.
