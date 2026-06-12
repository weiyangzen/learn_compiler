# Research: sources/llvm-project/clang-tools-extra/clang-tidy/GlobList.cpp

## Purpose
`GlobList.cpp` implements ordered positive/negative glob filtering for checks, warning-as-error filters, and NOLINT check lists.

## Important APIs/Data Structures
Important helpers are `consumeNegativeIndicator()`, `extractNextGlob()`, `createRegexFromGlob()`, `GlobList::GlobList()`, `GlobList::contains()`, and `CachedGlobList::contains()`. `GlobListItem` stores positivity, compiled regex, and original text.

## Control Flow
Construction splits comma/newline-separated globs, trims whitespace, interprets leading `-` as exclusion, converts `*` into regex `.*`, escapes regex metacharacters, and optionally drops negative globs. `contains()` walks items in reverse so the last matching glob wins. `CachedGlobList` memoizes query results in a mutable string map.

## Dependencies
It depends on `GlobList.h`, LLVM regex, string utilities, reverse iteration, and small strings.

## Integration Points
It is used by `ClangTidyContext` for enabled checks and warnings-as-errors, and by `NoLintDirectiveHandler` for suppression check lists.

## Risks
Only `*` is supported as a glob metacharacter. Empty input is treated as one glob matching an empty string. Cache state is mutable and not synchronized for concurrent access. Negative glob handling can be disabled, which changes semantics for NOLINT lists.

## Test/Build Signals
Test signals include last-match-wins behavior, escaped regex metacharacters, comma/newline splitting, negative glob inclusion or dropping, and cache-consistent repeated queries.

