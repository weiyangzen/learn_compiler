# Research: sources/llvm-project/clang/test/Modules/Inputs/objcAtKeywordMissingEnd.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/objcAtKeywordMissingEnd.h`
Intentionally missing `@end` after `@interface MissingEnd` and stray `@`; parser recovery fixture. Risk/study: malformed ObjC syntax is required.
