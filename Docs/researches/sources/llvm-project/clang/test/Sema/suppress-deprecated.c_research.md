# Research: sources/llvm-project/clang/test/Sema/suppress-deprecated.c

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/suppress-deprecated.c`
- Purpose: proves `-Wno-deprecated-declarations` fully suppresses use-site diagnostics for deprecated entities.
- Important symbols/configuration: only `OldFunction()` with `__attribute__((deprecated))` and one call site.
- Dependencies/integration: `%clang_cc1 -Wno-deprecated-declarations -verify`; pure warning-suppression check.
- Risks/study notes: small but important for option plumbing; any leaked diagnostic here means warning-group filtering regressed.
