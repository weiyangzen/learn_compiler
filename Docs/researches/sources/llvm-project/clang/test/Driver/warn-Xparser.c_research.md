# Research: sources/llvm-project/clang/test/Driver/warn-Xparser.c

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/warn-Xparser.c`
Regression test that unsupported `-Xparser` yields only an unused-argument warning, not a crash or hard error. This documents tolerant behavior for flags seen in some macOS build systems.
