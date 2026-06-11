# Research: sources/llvm-project/clang/test/Driver/darwin-ld-platform-version-macos-requires-darwin.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-ld-platform-version-macos-requires-darwin.c`
Purpose: ensures Darwin/macOS host requirements still produce `-platform_version macos` even with nonexistent SDK paths. Dependencies: temp fake SDK dir, Darwin-only requirement. Role: fallback-platform inference guard. Risk: host-only behavior and inferred SDK version coupling.
