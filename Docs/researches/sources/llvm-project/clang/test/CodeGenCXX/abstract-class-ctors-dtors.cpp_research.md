# Research: sources/llvm-project/clang/test/CodeGenCXX/abstract-class-ctors-dtors.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/abstract-class-ctors-dtors.cpp`
- Purpose: Verifies that Clang does not emit the complete constructor for an abstract class, while still emitting the base constructor and both destructor entry points for Itanium ABI lowering.
- Key points: abstract `A` has pure virtual `f`, out-of-line `A::A()` and `A::~A()`, and checks specifically forbid `_ZN1AC1Ev` while requiring `_ZN1AC2Ev`, `_ZN1AD2Ev`, and `_ZN1AD1Ev`. Study note: useful for understanding when abstractness suppresses complete-object ctor emission but not destructor variants.
