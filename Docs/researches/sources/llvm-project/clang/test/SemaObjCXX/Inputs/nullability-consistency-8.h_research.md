# Research: sources/llvm-project/clang/test/SemaObjCXX/Inputs/nullability-consistency-8.h

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaObjCXX/Inputs/nullability-consistency-8.h`
Tests nullability carried through typedefs (`mynonnull`) and how CF ownership attributes interact with pointer declarators and typedef’d pointer types. The interesting risk is outer-pointer completeness: typedef nullability does not automatically satisfy every enclosing pointer level.
