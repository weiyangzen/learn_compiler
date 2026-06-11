# Research: sources/llvm-project/clang/test/SemaObjCXX/Inputs/nullability-pragmas-generics-1.h

Source group: `group-006086-cfdbd628d42e`
Grouped report: `Docs/researches/groups/group-006086-cfdbd628d42e_research.md`

## `sources/llvm-project/clang/test/SemaObjCXX/Inputs/nullability-pragmas-generics-1.h`
Purpose: tests interaction between `assume_nonnull` and Objective-C lightweight generics bounds. Symbols: root class `B`, subclass `C`, generic interface `NSGeneric<T : B *>`, typedef `Generic_with_C`, and an out-of-pragma category redeclaration with conflicting bound `T : C *`. Integration role: checks that nullability/default-pointer context does not mask generic bound consistency errors. Risk/study note: the expected error is about bound conflict, so this file mainly guards AST redeclaration/type-parameter bookkeeping across pragma boundaries.
