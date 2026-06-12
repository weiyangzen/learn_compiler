# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/URITests.cpp

## Purpose
This file tests clangd URI parsing, creation, percent encoding/decoding, path resolution, UNC handling, platform conventions, and failure modes. It ensures file paths and `test:` URIs round-trip correctly for index and protocol use.

## Important APIs/Data Structures
The main APIs are `URI::create`, `URI::parse`, `URI::resolve`, `URI::resolvePath`, `URI::body`, `URI::scheme`, `URI::authority`, `URI::toString`, `percentEncode`, and `percentDecode`. Local helpers include `createOrDie`, `parseOrDie`, `resolveOrDie`, `resolvePathOrDie`, and matchers for scheme, authority, and body.

## Control Flow
Tests construct paths and URI strings, convert between them, and assert fields or resolved paths. Failure tests intentionally pass malformed inputs and expect errors. Platform-specific branches cover different path styles and UNC behavior.

## Dependencies
It depends on `URI.h`, `TestFS.h` for test path and `test:` scheme support, local matchers, and gtest/gmock. It also uses LLVM path style behavior through helper calls.

## Integration Points
URIs are used throughout clangd's LSP protocol and index storage, including symbol locations and references. These tests protect compatibility between filesystem paths, registered URI schemes, and serialized symbol locations.

## Risks
Path handling is platform-sensitive, especially drive letters, UNC authorities, separators, escaping, and relative path hints. Percent-encoding changes can break persisted index data or client/server path interop.

## Test/Build Signals
Signals are `PercentEncodingTest.*` and `URITest.*` cases passing on supported platforms. Failures typically show URI field mismatches, failed round-trips, incorrect path normalization, or missing error detection for malformed URI strings.
