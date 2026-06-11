# Research: sources/llvm-project/clang/test/SemaCXX/attr-format-Float16.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attr-format-Float16.cpp`
Purpose: checks `format(printf/scanf)` type checking for `_Float16` across several targets. `format` and `scan` are variadic templates, which also trigger GCC-compat warnings about not being true variadics. Integration role is format-string checking for half-precision types; study note: output and input mismatches are both covered.
