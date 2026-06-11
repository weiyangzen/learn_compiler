# Research: sources/llvm-project/clang/test/SemaObjCXX/Inputs/nullability-consistency-7.h

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaObjCXX/Inputs/nullability-consistency-7.h`
Framework-style header using `NS_ASSUME_NONNULL_BEGIN/END`, unavailable methods/properties, and subclass initializers. Main study note: some declarations like `instancetype` returns and pointer parameters still require explicit nullability even under assumed nonnull, so this file stresses completeness rules in realistic headers.
