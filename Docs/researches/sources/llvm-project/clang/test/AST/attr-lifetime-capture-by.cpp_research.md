# Research: sources/llvm-project/clang/test/AST/attr-lifetime-capture-by.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/attr-lifetime-capture-by.cpp`
Tests explicit and implicit `[[clang::lifetime_capture_by]]` propagation. It first checks a direct method attribute on `S::foo`, then relies on `[[gsl::Pointer()]]` types and STL-like `vector`/`map` declarations to verify inferred `LifetimeCaptureByAttr` on container APIs for pointer-like value types but not raw pointers or scalars; integration role is semantic attribute inference during template instantiation.
