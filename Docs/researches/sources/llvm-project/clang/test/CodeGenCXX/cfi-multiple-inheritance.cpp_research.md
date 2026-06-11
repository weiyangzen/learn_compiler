# Research: sources/llvm-project/clang/test/CodeGenCXX/cfi-multiple-inheritance.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-multiple-inheritance.cpp`
- Purpose: regression for CFI-nvcall with multiple inheritance and secondary-base calls.
- Key pieces: interfaces `A1`, `A2`, concrete `B`, and `foo()` calling `static_cast<A2*>(&b)->f2()`.
- Integration / risks / study notes: ensures the check uses the complete-object vtable/type metadata rather than getting confused by the secondary base; failure here would indicate bad subobject selection.
