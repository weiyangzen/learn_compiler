# Research: sources/llvm-project/clang/test/Parser/nested_function_prototype_overflow.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/nested_function_prototype_overflow.cpp`
- Purpose: analogous depth-limit stress test for nested function-pointer prototype declarators.
- Key details: very deep `void (*f)(...)` nesting passes normally; `FAIL` inserts one extra layer to trigger the same fatal depth error.
- Integration/risk/study notes: declarator recursion limit coverage.
