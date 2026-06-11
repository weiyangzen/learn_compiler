# Research: sources/llvm-project/clang/test/SemaCXX/alignof-sizeof-reference.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/alignof-sizeof-reference.cpp`
Purpose: tests `sizeof`/`alignof` on references, incomplete types, and overloaded function names, including the experimental constant interpreter. Important cases are `sizeof(s0&)`, `alignof(r)` as GNU extension, and ambiguous `&f` / `alignof(f_template<int>)`. Integration role is constant-expression and type completeness diagnostics; study note: this file mixes correctness and extension-warning coverage.
