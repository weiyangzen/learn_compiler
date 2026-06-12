# Research: sources/llvm-project/lld/Common/Strings.cpp

## Purpose
This file implements shared string matching and small string utilities. It supports exact-or-glob matchers, hexadecimal byte parsing, C identifier validation, and writing string buffers to files.

## Important APIs/Data Structures
`SingleStringMatcher` stores either an exact pattern, detected by surrounding double quotes, or an LLVM `GlobPattern`. `StringMatcher::match` returns true if any contained pattern matches. `parseHex` converts pairs of hex characters into bytes. `isValidCIdentifier` checks C identifier syntax. `saveBuffer` writes a `StringRef` to a path using `raw_fd_ostream`.

## Control Flow
Matcher construction parses patterns and reports invalid glob syntax through lld diagnostics. Matching is a straightforward exact/glob dispatch. `parseHex` consumes the string two characters at a time and returns an empty vector after reporting the first invalid byte. `saveBuffer` emits a creation error but still streams through the constructed object if possible.

## Dependencies
The file depends on common string declarations, error handling, lld LLVM aliases, LLVM string extras, filesystem support, glob patterns, algorithms, mutex, and vectors.

## Integration Points
Drivers and linker scripts use matchers for pattern-based options. `parseHex` is used by options that accept binary identifiers or byte strings. `saveBuffer` supports generated text artifacts such as maps or reproducer data.

## Risks
Odd-length hex strings produce a one-character final token that must parse as a byte; invalid input reports an error and returns partial failure as empty output. Exact matching uses literal surrounding quotes as syntax. `saveBuffer` reports open errors but does not abort by itself, so callers must observe error state.

## Test/Build Signals
Tests should cover exact quoted patterns, glob patterns, invalid globs, matcher lists, valid/invalid hex strings, odd-length hex, C identifier edge cases, and file write failures.
