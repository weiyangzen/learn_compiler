# Research: sources/llvm-project/clang/test/Index/code-completion.cpp

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/code-completion.cpp`
Major code-completion test for member access on inherited/converted types, overload candidate ranking, expression-context completions, and alias template completion. It uses intentionally broken include `nonexistent_header.h` to keep diagnostics present while still exercising completion behavior; risk is output ordering and context classification.
