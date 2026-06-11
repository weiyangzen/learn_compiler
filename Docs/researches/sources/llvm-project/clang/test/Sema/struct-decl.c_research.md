# Research: sources/llvm-project/clang/test/Sema/struct-decl.c

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/struct-decl.c`
- Purpose: broad regression file for struct declarations, duplicate members, nested tags, flexible array member placement, and invalid declaration specifiers on tag definitions.
- Important symbols/configuration: `struct foo` uses null-pointer member-address folding in array bounds; `struct datatag` / `FollowedBy*` / `InAnonymous*` cover flexible-array-containing members not at end; `hiding_*` checks value vs tag namespace interactions.
- Dependencies/integration: `%clang_cc1 -verify`; exercises constant folding, GNU extension warnings, duplicate member detection, and ignored specifier diagnostics.
- Risks/study notes: highly diagnostic-text dependent; many cases are ABI/layout-adjacent because flexible array placement and anonymous aggregates affect record layout rules.
