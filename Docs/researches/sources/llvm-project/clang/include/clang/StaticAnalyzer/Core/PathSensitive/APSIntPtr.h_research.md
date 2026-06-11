# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/APSIntPtr.h

Source group: `group-004815-a12c57d1864a`
Grouped report: `Docs/researches/groups/group-004815-a12c57d1864a_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/APSIntPtr.h`
Purpose: thin non-owning wrapper around `llvm::APSInt` objects owned elsewhere, specifically `BasicValueFactory`. Important symbols are `APSIntPtr::unsafeConstructor`, pointer-like accessors/operators, and comparison overloads; the class intentionally has no null state and deletes default construction. Integration role is cheap persistent integer handles throughout path-sensitive state; main risk is lifetime unsafety if created outside `BasicValueFactory`, which the comments explicitly warn about.
