# Research: sources/llvm-project/clang/test/CodeGen/windows-seh-EHa-CppCondiTemps.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/windows-seh-EHa-CppCondiTemps.cpp`
Complex Windows SEH test covering temporary object lifetimes from conditional expressions, pass-by-value ABI temps, and return-by-value temps with inheritance. Key classes `B1/B2/B3` and functions `bar`, `goo`, `main` validate scope begin/end placement around constructors/destructors; integration role is object lifetime + EH cleanup scheduling, with risk from exact call ordering assumptions.
