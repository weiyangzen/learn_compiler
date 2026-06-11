# Research: sources/llvm-project/clang/test/SemaCXX/type-aware-class-scoped-mismatched-constraints.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/type-aware-class-scoped-mismatched-constraints.cpp`
Purpose: major C++26 extension test for class-scoped type-aware `operator new/delete` matching rules. Important symbols: local `std::type_identity`, configurable default delete signature via `DEFAULT_DELETE`, many invalid classes (`Invalid1`..`Invalid12`), runtime resolution probes (`TestClass1/2`, `Baseclass*`, constrained templates, anonymous classes). Dependencies/integration: depends on `__has_extension(cxx_type_aware_allocators)`, aligned/sized delete flags, constraints, inheritance, and same-scope matching requirements; all diagnostics are `-verify`ed. Risks/study notes: central semantic reference for this extension, especially scope matching, inheritance non-transparency, constrained cleanup operators, and anonymous/typedef’d class edge cases.
