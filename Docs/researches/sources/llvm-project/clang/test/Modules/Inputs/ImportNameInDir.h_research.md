# Research: sources/llvm-project/clang/test/Modules/Inputs/ImportNameInDir.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/ImportNameInDir.h`
Imports `<NameInDir/NameInDir.h>` then `#undef NAME_IN_DIR`; fixture for import-by-framework-name and macro cleanup. Risk/study: verifies import doesn’t crash and macro is visible.
