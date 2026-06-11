# Research: sources/llvm-project/clang/test/SemaCXX/ambiguous-builtin-unary-operator.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ambiguous-builtin-unary-operator.cpp`
Purpose: checks ambiguity among built-in unary `++` candidates induced by multiple conversion operators. `C` and `C1` inherit conversion paths to integral and pointer/reference types, forcing Clang to emit all built-in candidate notes. Integration role is builtin-operator candidate generation; study note: volatile-qualified reference candidates are explicitly covered.
