# Research: sources/llvm-project/clang/test/CodeGenCXX/template-static-var-defer.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/template-static-var-defer.cpp`
Minimal regression ensuring an unused templated static variable definition does not force any function emission at all. The `not grep define` run line is the essence: CodeGen should defer everything successfully.
