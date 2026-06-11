# Research: sources/llvm-project/clang/test/SemaCXX/attr-exclude_from_explicit_instantiation.local-class.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attr-exclude_from_explicit_instantiation.local-class.cpp`
Purpose: verifies the exclusion attribute is ignored on local classes and their members. `N0::f<T>` and `N1::g(T)` both use local types to force normal instantiation behavior and diagnostics. Integration role is scope-based applicability rules.
