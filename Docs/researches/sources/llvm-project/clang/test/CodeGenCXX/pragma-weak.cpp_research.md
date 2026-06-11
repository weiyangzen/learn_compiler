# Research: sources/llvm-project/clang/test/CodeGenCXX/pragma-weak.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-weak.cpp`
`#pragma weak` behavior for C++ entities: source-level names generally do not map to weak C++ mangled symbols, except the exact `extern "C"` case `baz`. Study this if changing pragma name resolution against ABI mangling.
