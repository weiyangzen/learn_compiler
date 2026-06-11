# Research: sources/llvm-project/clang/test/CodeGenCXX/weak-extern-typeinfo.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/weak-extern-typeinfo.cpp`
Purpose: test how a weak polymorphic base propagates weak or linkonce RTTI/name emission through derived and virtual-derived classes. Important symbols are weak class `A`, derived `B`, multiple-inheritance `C`, virtual chain `V1`/`V2`, and checks for `_ZTI*`/`_ZTS*` linkage kinds. Dependencies are Itanium RTTI emission rules and weak type semantics. Study note: the file is about typeinfo/name linkage, not vtables, and distinguishes weak-derived classes from ordinary non-polymorphic bases like `T`/`T1`.
