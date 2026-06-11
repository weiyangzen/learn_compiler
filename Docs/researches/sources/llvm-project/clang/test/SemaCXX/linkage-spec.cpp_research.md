# Research: sources/llvm-project/clang/test/SemaCXX/linkage-spec.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/linkage-spec.cpp`
- `Purpose / integration`: Comprehensive semantic test for C vs C++ language linkage, redeclarations, namespaces inside linkage blocks, overload conflicts, typedefs, and retained-linkage diagnostics.
- `Key points`: Covers nested `extern "C"`/`extern "C++"`, overload resolution (`g`), repeated variable declarations, friend-like linkage effects, anonymous namespaces, function definitions across namespace scopes, and `-Wretained-language-linkage` behavior in `PR17337`. Risk areas are redeclaration merging and function type vs entity linkage distinction.
