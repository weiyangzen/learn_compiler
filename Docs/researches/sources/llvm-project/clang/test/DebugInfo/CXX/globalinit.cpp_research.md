# Research: sources/llvm-project/clang/test/DebugInfo/CXX/globalinit.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/globalinit.cpp`
Purpose: checks debug locations on multiple `__cxx_global_var_init*` helpers, including suppression for `nodebug` globals. Key symbols are `crash`, `test`, statics `i/j/k`, and `main`. Integration is per-global initializer DI emission policy.
