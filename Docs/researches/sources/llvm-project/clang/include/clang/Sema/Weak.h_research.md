# Research: sources/llvm-project/clang/include/clang/Sema/Weak.h

Source group: `group-004812-6b312b24d08c`
Grouped report: `Docs/researches/groups/group-004812-6b312b24d08c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/Weak.h`
Tiny utility type for recording `#pragma weak` targets. `WeakInfo` stores an optional alias `IdentifierInfo*` plus source location, deletes direct equality operators, and supplies `DenseMapInfoByAliasOnly` so map identity/hash depend only on the alias pointer. Dependencies are just `SourceLocation` and `DenseMapInfo`; integration is as sema/preprocessor bookkeeping for weak declarations. Risk is intentional loss of location in map equality: two entries with the same alias compare equal regardless of where they came from.
