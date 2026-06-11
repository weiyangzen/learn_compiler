# Research: sources/llvm-project/clang/test/SemaCXX/printf-cstr.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/printf-cstr.cpp`
Variadic format-checking counterpart for ordinary functions and constructors, with C++ object arguments that may or may not provide `c_str()`. `HasCStr`, `HasNoCStr`, `printf`, `sprintf`, and constructor `Printf(const char*,...)` check both hard type mismatches and the special C++03 “did you mean to call `c_str()`?” note. Integration is format checking plus non-POD varargs diagnostics across language modes.
