# Research: sources/llvm-project/clang/test/Sema/Inputs/lifetime-analysis.h

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/Inputs/lifetime-analysis.h`
Purpose: large mock standard-library header for lifetime analysis tests. Important symbols include minimal `std::vector`, `map`, `set`, `string`, `optional`, `unique_ptr`, `shared_ptr`, iterators, `initializer_list`, `function`, and the `[[gsl::Pointer]]` iterator. Role: supplies just enough API surface for flow/lifetime analysis without pulling in libc++; risk is that semantics are intentionally approximate, so only names/shapes should be inferred from it.
