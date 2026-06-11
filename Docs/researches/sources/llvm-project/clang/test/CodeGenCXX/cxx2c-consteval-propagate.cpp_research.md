# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx2c-consteval-propagate.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx2c-consteval-propagate.cpp`
Purpose: regression ensuring a consteval default member initializer is propagated as a constant into a non-constexpr constructor body without emitting runtime side effects. Important symbols are `GH63742::f`, `SS::x`, and `SS::SS()`; check confirms only `store i32 42` appears. Integration role: immediate-evaluation propagation smoke test.
