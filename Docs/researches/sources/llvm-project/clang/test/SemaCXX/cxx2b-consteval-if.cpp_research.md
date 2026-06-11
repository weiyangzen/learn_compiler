# Research: sources/llvm-project/clang/test/SemaCXX/cxx2b-consteval-if.cpp

Source group: `group-006069-2f5f4099b636`
Grouped report: `Docs/researches/groups/group-006069-2f5f4099b636_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx2b-consteval-if.cpp`
Purpose: tests `if consteval` / `if !consteval` semantics in C++23, especially return-type deduction and immediate-context warnings. Important symbols are `f/g/h/i`, the “always true in an immediate context” warning, and a discarded `if constexpr(false)` block showing that immediate invocation can still appear in discarded code. Integration role is parser/semantic handling of the new statement form; risk is wrong branch-context classification during return deduction.
