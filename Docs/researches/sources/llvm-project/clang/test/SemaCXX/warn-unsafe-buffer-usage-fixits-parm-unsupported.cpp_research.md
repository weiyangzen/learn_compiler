# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-parm-unsupported.cpp

Source group: `group-006084-f5455fd44930`
Grouped report: `Docs/researches/groups/group-006084-f5455fd44930_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-parm-unsupported.cpp`
Purpose: enumerates unsupported parameter-fixit situations while still expecting ordinary unsafe-buffer warnings. Important blockers: typedef-/macro-defined pointer types, invalid `TypeLoc` source locations, constructors/destructors/methods/operators/lambdas/templates/variadics/constexpr/try-block functions, array-to-pointer decay of multidimensional arrays, default arguments, macro-generated names, and unnamed parameters. Integration role is documenting hard limits of the current parameter fixer. Study note: one positive control (`typeLocSourceLocationValid`) proves the infrastructure still fixes ordinary plain-pointer parameters.
