# Research: sources/llvm-project/clang/test/ParserSYCL/unique_stable_name.cpp

Source group: `group-006022-5065960997bd`
Grouped report: `Docs/researches/groups/group-006022-5065960997bd_research.md`

## `sources/llvm-project/clang/test/ParserSYCL/unique_stable_name.cpp`
Purpose: parser/sema tests for `__builtin_sycl_unique_stable_name` on device compilation, covering missing parens, multi-argument misuse, value-vs-type confusion, bad statements in type position, namespace types, and dependent `typename T::good_type`. Integration role: locks the builtin’s syntax as “takes exactly one type argument in parens”. Risks/study notes: the builtin is type-oriented, so many diagnostics are parser-like but semantically about expecting a type name.
