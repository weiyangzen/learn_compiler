# Research: sources/llvm-project/clang/test/SemaCXX/alloc-align-attr.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/alloc-align-attr.cpp`
Purpose: validates `alloc_align` attribute semantics on member functions, dependent return types, dependent parameter types, and non-power-of-two / oversized runtime values. Important symbols are `dependent_ret`, `dependent_param_struct`, `dependent_param_func`, and the GH26612 crash-adjacent template case. Integration role is attribute argument indexing and pointer-return validation; study note: the file distinguishes parse-time acceptance from instantiation-time errors.
