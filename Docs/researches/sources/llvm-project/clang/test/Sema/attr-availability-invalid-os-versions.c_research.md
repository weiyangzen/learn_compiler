# Research: sources/llvm-project/clang/test/Sema/attr-availability-invalid-os-versions.c

Source group: `group-006047-b1010955bbc6`
Grouped report: `Docs/researches/groups/group-006047-b1010955bbc6_research.md`

## `sources/llvm-project/clang/test/Sema/attr-availability-invalid-os-versions.c`
Purpose: verifies diagnostics and fallback remapping for invalid Apple OS version numbers that fall into disallowed ranges. Important symbols are `invalid_dep`, `invalid_obsolete`, `invalid_intro`, `invalid_watch_intro`, `invalid_catalyst_intro`, `invalid_intro_multiple`. Dependencies are Darwin 25 triple and availability version-normalization logic. Integration role: codifies warning text and “implicitly treating version as …” recovery behavior. Risk/study note: multiple platform attrs on one decl are intentionally used to prove only the invalid platform member warns.
