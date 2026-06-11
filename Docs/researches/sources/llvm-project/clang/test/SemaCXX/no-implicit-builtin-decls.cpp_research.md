# Research: sources/llvm-project/clang/test/SemaCXX/no-implicit-builtin-decls.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/no-implicit-builtin-decls.cpp`
Tiny check that C++ mode does not implicitly declare undeclared functions like `malloc`. The later `int malloc(double);` ensures the earlier call really diagnoses undeclared use rather than later mismatch. Integration is core name lookup / declaration rules; low risk except diagnostic wording.
