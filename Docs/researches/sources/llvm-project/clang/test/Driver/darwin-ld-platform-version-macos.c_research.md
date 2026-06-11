# Research: sources/llvm-project/clang/test/Driver/darwin-ld-platform-version-macos.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-ld-platform-version-macos.c`
Purpose: exercises macOS linker version behavior, including arm64 minimum-version bump to 11.x, `darwin19` aliasing, no-SDK fallback, and explicit version preservation. Important split is old `-macosx_version_min` vs new `-platform_version`. Role: central regression coverage for modern Darwin platform-version logic. Risk: arch- and SDK-dependent normalization rules are subtle.
