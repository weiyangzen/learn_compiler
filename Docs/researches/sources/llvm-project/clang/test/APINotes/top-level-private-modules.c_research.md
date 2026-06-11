# Research: sources/llvm-project/clang/test/APINotes/top-level-private-modules.c

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/test/APINotes/top-level-private-modules.c`
- Purpose: verifies APINotes on top-level private modules/framework private headers affect imported symbol types.
- Important symbols/config: `-Wno-private-module`, `-verify`; assigns `PrivateLib` and `TopLevelPrivateKit_Private` to `void *` expecting incompatible-type errors mentioning `float`.
- Dependencies/integration: imports both top-level private headers.
- Risks/study notes: demonstrates APINotes can effectively retcon the visible type of a symbol from its header spelling.
