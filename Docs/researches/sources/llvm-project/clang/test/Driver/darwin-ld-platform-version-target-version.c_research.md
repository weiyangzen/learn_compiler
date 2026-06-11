# Research: sources/llvm-project/clang/test/Driver/darwin-ld-platform-version-target-version.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-ld-platform-version-target-version.c`
Purpose: checks “zippered” target + target-variant linker emission for macOS and Mac Catalyst. Important symbols are paired `-platform_version` entries and their order, with different behavior for old vs new linkers on arm64. Role: protects dual-platform linking metadata. Risk: variant inversion/order bugs are plausible.
