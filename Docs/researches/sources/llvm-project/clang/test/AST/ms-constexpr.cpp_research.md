# Research: sources/llvm-project/clang/test/AST/ms-constexpr.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/ms-constexpr.cpp`
Companion test for `[[msvc::constexpr]]` on ordinary and virtual functions plus attributed return statements inside `constexpr` wrappers. Important symbols are `f1`, `f2`, and `S1::{vm,cm}`; integration role is AST representation of MSVC-specific constexpr annotations under compatibility mode.
