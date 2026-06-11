# Research: sources/llvm-project/clang/test/SemaCXX/new-null.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/new-null.cpp`
Checks Clang’s warning policy for `operator new` / `operator new[]` implementations that return null, under C++98 and C++11. Important cases are `throw()`, `noexcept`, value-dependent returns, and template-instantiated exception specifications (`S4`, `S5`); this integrates with Sema’s null-return analysis for allocation functions. Risk is mostly wording / mode sensitivity between pre-C++11 null-pointer-constant rules and newer `noexcept` semantics.
