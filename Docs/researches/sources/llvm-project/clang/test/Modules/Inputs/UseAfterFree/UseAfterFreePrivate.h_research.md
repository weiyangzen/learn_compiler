# Research: sources/llvm-project/clang/test/Modules/Inputs/UseAfterFree/UseAfterFreePrivate.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/UseAfterFree/UseAfterFreePrivate.h`
`@import UseAfterFreePublic;` private header importing public one. Role is lifetime/use-after-free regression in module ownership. No local symbols.
