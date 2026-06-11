# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx1z-noexcept-function-type.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1z-noexcept-function-type.cpp`
Purpose: tiny regression ensuring the builtins `__builtin_operator_new/delete` still lower to ordinary allocation/deallocation entry points with C++17 noexcept function types in play. Important symbols are `builtin_new` and `builtin_delete`; checks only assert calls to `_Znwm` and `_ZdlPv`. Integration role: smoke test against front-end crashes/mis-resolution.
