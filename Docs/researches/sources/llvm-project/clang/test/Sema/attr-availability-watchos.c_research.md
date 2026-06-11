# Research: sources/llvm-project/clang/test/Sema/attr-availability-watchos.c

Source group: `group-006047-b1010955bbc6`
Grouped report: `Docs/researches/groups/group-006047-b1010955bbc6_research.md`

## `sources/llvm-project/clang/test/Sema/attr-availability-watchos.c`
Purpose: tests watchOS availability mapping from iOS and direct watchOS attrs, including deprecated/obsoleted inference and SDK-assisted remapping. Important symbols are `f0`..`f9`, `f0_watchos`..`f6_watchos`, `deprecatedAfterIntroduced`, and test functions. Dependencies are watchOS triples with optional WatchOS SDK version map. Integration role: counterpart to tvOS tests, specifying watchOS inheritance and precedence rules. Risks/study notes: `f6` shows some iOS deprecations are too new to map onto watchOS 4 and therefore do not warn.
