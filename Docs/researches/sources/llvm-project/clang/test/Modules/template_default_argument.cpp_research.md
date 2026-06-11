# Research: sources/llvm-project/clang/test/Modules/template_default_argument.cpp

Source group: `group-005841-138995ee7dca`
Grouped report: `Docs/researches/groups/group-005841-138995ee7dca_research.md`

## `sources/llvm-project/clang/test/Modules/template_default_argument.cpp`
- Purpose: C++20 modules test that exported templates can use default template arguments originating from non-exported global-module headers.
- Important symbols/configuration: `templ<T, U=T>`, `templ_func<T, U=void>()`, and exported `bar<G>()` which returns `templ<G>` and calls `templ_func<G>()`.
- Dependencies/integration: `B.cppm` includes `templ.h` in the global module fragment, exports module `B`, and `Use.cpp` imports `B` and calls `bar<int>()`.
- Risks/study notes: validates that serialized interface information retains enough default-argument data for downstream users even when the defining header itself is not re-included.
