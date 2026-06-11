# Research: sources/llvm-project/clang/test/Driver/darwin-invalid-os-versions.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-invalid-os-versions.c`
Purpose: negative tests for invalid Darwin target OS version syntax embedded in `-target` or target variant. Important coverage includes iOS, watchOS, macOS, Mac Catalyst, visionOS, tvOS. Role: diagnostic contract for version parser; risk is any change to accepted version grammar/messages. Study: this complements range-based validation in other files.
