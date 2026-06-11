# Research: sources/llvm-project/clang/test/OpenMP/target_map_codegen_13.cpp

Source group: `group-005925-30f09505bf88`
Grouped report: `Docs/researches/groups/group-005925-30f09505bf88_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_13.cpp`
- **Purpose:** Implicit mapping of class members accessed through `this` inside a member function target region.
- **Important symbols/configuration:** Class `SSS` has members `int a; double b;` and method `foo(int c)` containing `#pragma omp target`. Checks verify five map entries: the base `this` object/pointer bookkeeping, member-of map entries for `a` and `b`, scalar capture of `c`, and the null trailer.
- **Dependencies/integration role:** Tests how Clang lowers implicit class-member access into OpenMP member-of mappings, including size metadata and outlined kernel signature `(ptr this, scalar c, dyn_ptr)`.
- **Risks/study notes:** This file is the clearest member-of mapping example in the set. The important nuance is that the target region does not just capture `this` wholesale; it emits structured component mappings for the referenced fields.
