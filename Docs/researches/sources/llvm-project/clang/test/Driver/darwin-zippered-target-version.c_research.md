# Research: sources/llvm-project/clang/test/Driver/darwin-zippered-target-version.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-zippered-target-version.c`
Purpose: linker-side companion to target-variant tests, verifying old-linker min-version flags for zippered macOS/Catalyst outputs. Role: dual-platform linker CLI contract pre-`-platform_version`. Risk: missing variant flags or wrong order per arch.
