# Research: sources/llvm-project/clang/test/PCH/modified-header-error.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/modified-header-error.c`
Purpose: checks the user-facing fatal error when a transitively included header changes after PCH generation. The source includes `header2.h`, while the PCH was built from `header1.h` that itself includes `header2.h`; modifying `header2.h` must invalidate the PCH with the expected message. Integration role is file timestamp/content validation for dependent headers.
