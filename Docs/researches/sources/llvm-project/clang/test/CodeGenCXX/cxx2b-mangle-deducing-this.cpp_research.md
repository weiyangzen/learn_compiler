# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx2b-mangle-deducing-this.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx2b-mangle-deducing-this.cpp`
Purpose: focused mangling test for explicit object parameter member functions across access levels and overload sets. Important symbols are `S::a`..`i`, `test()`, and `StaticAndExplicit::f`; checks confirm calls use `_ZNH...` manglings for explicit-object members while static overloads keep ordinary member names. Risk: purely ABI naming, so small mangler changes will ripple here.
