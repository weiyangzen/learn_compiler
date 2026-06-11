# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx2a-three-way-comparison.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx2a-three-way-comparison.cpp`
Purpose: tests operator `<=>` codegen/mangling for defaulted comparison operators and built-in comparisons, including vtable slot placement on Itanium. Important symbols are `Primary`, `X`, `Y`, `A::operator<=>`, free `operator<=>`, `f`, and `builtin_cmp`; checks cover mangled spellings, vtable entry order, and builtin compare lowering. Risk: mixes semantic operator generation with ABI layout, so both front-end and Itanium ABI changes matter.
