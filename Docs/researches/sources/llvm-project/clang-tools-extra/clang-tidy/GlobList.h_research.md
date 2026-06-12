# Research: sources/llvm-project/clang-tools-extra/clang-tidy/GlobList.h

## Purpose
`GlobList.h` declares the glob-list filter abstraction used throughout clang-tidy.

## Important APIs/Data Structures
Key APIs are `GlobList(StringRef Globs, bool KeepNegativeGlobs = true)`, virtual `contains(StringRef)`, `getItems()`, and `CachedGlobList` overriding `contains()` with memoization.

## Control Flow
Callers construct a list from user config or NOLINT text, then call `contains()` to decide whether a check name or diagnostic name is selected. Derived cached lists avoid repeated regex scans for identical strings.

## Dependencies
The header depends on Clang basic LLVM aliases, LLVM small vectors, string maps, string refs, and regex.

## Integration Points
It integrates with check selection, warnings-as-errors, header-like filters indirectly through contexts, and NOLINT suppression.

## Risks
The matching semantics are ordered and may surprise users expecting set union. `getItems()` exposes implementation items including regex objects but the item type remains private to the class scope.

## Test/Build Signals
Build signals are successful construction from option strings. Runtime tests should validate positive/negative patterns, `*` matching, empty strings, and caching behavior.

