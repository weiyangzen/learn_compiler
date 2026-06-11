# Research: sources/llvm-project/clang/test/SemaCXX/sugared-auto.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/sugared-auto.cpp`
Purpose: similar to `sugar-common-types.cpp`, but focused on `auto` / `decltype(auto)` deduction preserving alias sugar in diagnostics. Important symbols: alias families (`Animal/Man/Dog`, pointers, `Virus`, `Plant`), deduction cases in variables, lambdas, macros `TEST_AUTO`/`TEST_DAUTO`, exception-specification cases, matrices/vectors, and overloaded-function failure in `non_deduced`. Dependencies/integration: Objective-C++, blocks, ARC, matrix support, MS extensions, and multiple standard modes; every failure is crafted so Clang prints the deduced type. Risks/study notes: strong study file for how deduced function return types are canonically computed while diagnostics try to preserve aliases.
