# Research: sources/llvm-project/clang/test/Layout/ms-x86-declspec-empty_bases.cpp

Source group: `group-005834-5153642fa30e`
Grouped report: `Docs/researches/groups/group-005834-5153642fa30e_research.md`

## `sources/llvm-project/clang/test/Layout/ms-x86-declspec-empty_bases.cpp`
Purpose: validates `__declspec(empty_bases)` across ordinary C++, HIP/CUDA device compilations, alignment-heavy empty bases, and interaction with `[[msvc::no_unique_address]]`. Important namespaces `test1`..`test5` show whether the declspec is honored on the annotated class only, how it affects empty-base coalescing, and how aligned empty bases and empty members are still represented. Integration role: this is both ABI and target-portability coverage for a Microsoft extension that must survive auxiliary-target/device-compilation paths; risk is inconsistent behavior across frontends or when combined with newer empty-object optimizations.
