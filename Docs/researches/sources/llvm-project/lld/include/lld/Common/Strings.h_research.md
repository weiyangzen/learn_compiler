# Research: sources/llvm-project/lld/include/lld/Common/Strings.h

## Purpose
Declares shared string parsing, matching, and file-saving utilities.

## Important APIs/Data Structures
`parseHex`, `isValidCIdentifier`, `saveBuffer`, `SingleStringMatcher`, and `StringMatcher` are the main APIs. Matchers support exact quoted strings and glob patterns.

## Control Flow
Callers parse hex strings into bytes, validate exported or generated identifiers, save buffers, and build one-or-many matchers for symbol or section names.

## Dependencies
Depends on LLVM `ArrayRef`, `SmallVector`, `StringRef`, `GlobPattern`, and C++ strings/vectors.

## Integration Points
Used by option parsing and backend features that accept symbol patterns, exclude/include lists, or binary byte strings.

## Risks
Pattern semantics are user-visible. Exact-match quoting must not accidentally glob, and trivial match-all detection affects fast paths.

## Test/Build Signals
String utility unit tests and backend pattern-option lit tests validate behavior.
