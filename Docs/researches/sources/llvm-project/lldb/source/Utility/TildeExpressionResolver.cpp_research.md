# Research: sources/llvm-project/lldb/source/Utility/TildeExpressionResolver.cpp

## Purpose
Implements tilde expansion and completion support for filesystem paths. The standard resolver resolves exact tilde expressions and, on supported platforms, lists matching users for partial expressions.

## Important APIs/Data Structures
`StandardTildeExpressionResolver::ResolveExact` resolves a standalone tilde expression through `llvm::sys::fs::real_path`. `ResolvePartial` fills a `StringSet` with `~user/` completions. `TildeExpressionResolver::ResolveFullPath` expands the leading tilde component and appends the remaining path suffix.

## Control Flow
Exact and partial resolution assert that the input contains no path separators and begins with `~` or is empty. Full-path resolution skips non-tilde paths, isolates the leading tilde component, resolves it exactly, and appends the remainder if successful.

## Dependencies
Uses LLVM filesystem/path utilities, small vectors, string sets, raw streams, and POSIX passwd enumeration on non-Windows/non-Android platforms.

## Integration Points
Command-line path completion and path normalization can use this resolver before filesystem access.

## Risks
Partial completion is disabled on Windows and Android. Exact resolution depends on `real_path`, so missing users or inaccessible home paths return failure. Assertions enforce caller preconditions in debug builds.

## Test/Build Signals
Tests should cover non-tilde passthrough, `~` exact expansion, `~user/path` suffix preservation, failed exact resolution, partial completion where passwd APIs are available, and platform-disabled partial resolution.
