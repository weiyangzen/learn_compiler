# Research: sources/llvm-project/clang/test/CodeGen/windows-seh-EHa-CppDtors01.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/windows-seh-EHa-CppDtors01.cpp`
Destructor-unwinding regression for multiple stack objects under async SEH. `crash` builds `A/B/C` objects and faults after each; integration role is verifying nested cleanup scopes and `__try/__except` unwinding, with study notes on the direct link between object creation order and emitted `seh.scope` nesting.
