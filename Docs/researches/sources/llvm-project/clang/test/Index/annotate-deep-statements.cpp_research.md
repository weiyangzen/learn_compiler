# Research: sources/llvm-project/clang/test/Index/annotate-deep-statements.cpp

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/annotate-deep-statements.cpp`
Stress test for token annotation on an extremely deep chained call AST (`s()()()...`) to prevent stack overflow. It is unsupported under ASan/UBSan because sanitizer stack overhead can mask the intended limit.
