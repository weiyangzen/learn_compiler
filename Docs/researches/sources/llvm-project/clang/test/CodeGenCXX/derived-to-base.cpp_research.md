# Research: sources/llvm-project/clang/test/CodeGenCXX/derived-to-base.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/derived-to-base.cpp`
Purpose: baseline derived/base pointer/reference conversions, including downcasts, rvalue aggregate conversions, and volatile preservation. Important symbols are `A/B`, functions `f`, `PR5965::f`, `test3::foo`, and `PR127683::Obj`; checks verify simple returns/no branches for zero-offset conversions and preserve `volatile` on base-member access through a derived object. Study note: this is foundational pointer-adjustment coverage.
