# Research: sources/llvm-project/clang/test/Headers/crash-instantiated-in-scope-cxx-modules3.cpp

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/crash-instantiated-in-scope-cxx-modules3.cpp`
- Purpose: PCH deserialization regression for deeply nested lambdas inside a template.
- Notes: `b<T>()` nests five lambdas and is instantiated by `foo`; this targets stability of deserialized local declaration scopes rather than codegen.
