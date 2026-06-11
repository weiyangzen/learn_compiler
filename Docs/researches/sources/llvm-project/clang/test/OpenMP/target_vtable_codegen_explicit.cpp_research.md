# Research: sources/llvm-project/clang/test/OpenMP/target_vtable_codegen_explicit.cpp

Source group: `group-005979-03a9cd4df681`
Grouped report: `Docs/researches/groups/group-005979-03a9cd4df681_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_vtable_codegen_explicit.cpp`
- **Purpose:** verifies that explicitly mapped polymorphic objects force host and device emission of `Derived` vtable/comdat members.
- **Important symbols/config:** `Base` with virtual destructor and `BaseA`, `Derived` overriding `BaseA` and adding `DerivedB`, `#pragma omp target data map(to: d, a)` and inner `#pragma omp target map(d)`; checks comdats and `_ZTV7Derived`.
- **Dependencies/integration:** `-fopenmp-version=52`, NVPTX device IR, `FileCheck` against mangled destructor/member names plus vtable definition.
- **Risks/study notes:** uses a `Base&` alias to a mapped `Derived`, so the regression point is emission triggered by mapping rather than direct `Derived` method use.
