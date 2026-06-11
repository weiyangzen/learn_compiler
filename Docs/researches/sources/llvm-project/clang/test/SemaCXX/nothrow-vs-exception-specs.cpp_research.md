# Research: sources/llvm-project/clang/test/SemaCXX/nothrow-vs-exception-specs.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/nothrow-vs-exception-specs.cpp`
Comprehensive compatibility test between GNU / MS `nothrow` attributes and C++ exception specifications. Important symbols are `f1`..`f8`, `foo1`..`foo7`, class `S`, `PR42100`, and function-pointer/reference conversions; it checks matching declarations, ignored-conflict warnings, override strictness, and type-system effects. Integration spans attribute merging, `noexcept` computation, redeclaration checking, and callable type conversion.
