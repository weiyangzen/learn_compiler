# Research: sources/llvm-project/clang/test/Sema/switch-availability.c

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/switch-availability.c`
- Purpose: tests how enum availability/deprecation attributes interact with `-Wswitch` and case coverage.
- Important symbols/configuration: `SwitchOne..Four` cover unavailable, deprecated, future-introduced, and C++ `[[deprecated]]` enumerators; `NO_DEPRECATED_CASE` controls whether mentioning a deprecated case should itself warn.
- Dependencies/integration: macOS 10.12 triple with `-Wswitch -Wreturn-type`; exercises platform availability metadata in switch exhaustiveness.
- Risks/study notes: combines two warning systems; this file documents that unavailable enum values may be ignored for coverage while deprecated ones still affect missing-case analysis.
