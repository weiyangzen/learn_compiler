# Research: sources/llvm-project/clang/test/SemaCXX/placement-new-bound-member-function.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/placement-new-bound-member-function.cpp`
Verifies placement-new arguments that are bound member function expressions must be actual calls, not references to member functions. The file systematically tests direct calls, pointer-to-member calls, template member calls, and all invalid non-called variants. Integration is placement-new argument parsing combined with member-function reference diagnostics.
