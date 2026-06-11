# Research: sources/llvm-project/clang/test/SemaObjCXX/Inputs/nullability-consistency-6.h

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaObjCXX/Inputs/nullability-consistency-6.h`
Assume-nonnull-region input with file-scope pointers, `void **`, and weak properties with and without explicit `null_unspecified`. It checks that both pointer layers can still require annotation even inside an assumed-nonnull region.
