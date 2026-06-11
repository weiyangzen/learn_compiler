# Research: sources/llvm-project/clang/test/Driver/darwin-ld-platform-version-maccatalyst.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-ld-platform-version-maccatalyst.c`
Purpose: verifies Mac Catalyst always links with `-platform_version "mac catalyst"` and SDK mapping yields target SDK `13.1` from macOS 10.15 SDK. Role: Catalyst platform-name normalization check. Risk: SDK-to-Catalyst-version mapping is easy to regress.
