# Research: sources/llvm-project/clang/test/CodeGenCXX/vtable-cast-crash.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/vtable-cast-crash.cpp`
Purpose: minimal regression for a prior crash in vtable/cast-related codegen during normal constructor/destructor emission. Important symbols are polymorphic `A`, derived `B`, and out-of-line `B::B` / `B::~B`; there are no FileCheck assertions, so “no crash” is the contract. Dependencies are Itanium ABI codegen paths for vtable setup in derived ctors/dtors. Study note: this is a sentinel test, so its value is coverage of an old failure mode, not IR shape.
