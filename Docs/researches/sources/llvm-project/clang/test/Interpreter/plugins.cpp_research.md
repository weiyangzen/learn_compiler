# Research: sources/llvm-project/clang/test/Interpreter/plugins.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/Interpreter/plugins.cpp`
Purpose: checks `clang-repl` can load an AST plugin and still execute code. Important config: loads `PrintFunctionNames` plugin and expects plugin-emitted `top-level-decl` traces for `i` and `r1`. Integration: plugin pipeline plus REPL coexistence. Risk/study: depends on plugin/examples build features.
