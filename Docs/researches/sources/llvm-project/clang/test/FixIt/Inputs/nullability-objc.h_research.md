# Research: sources/llvm-project/clang/test/FixIt/Inputs/nullability-objc.h

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/FixIt/Inputs/nullability-objc.h`
Input header used by nullability fix-it tests for Objective-C pointer spellings. It enumerates several pointer forms (`id<Protocol>`, class pointers, parameterized class pointers) and encodes expected warning notes plus exact `_Nullable`/`_Nonnull` insertion columns via `CHECK`; integration role is as reusable fixture data, not a standalone run target. Risk: spacing-sensitive insert locations are brittle across parser/tokenization changes.
