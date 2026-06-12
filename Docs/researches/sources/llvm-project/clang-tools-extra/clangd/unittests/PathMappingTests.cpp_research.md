# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/PathMappingTests.cpp

## Purpose
This file tests parsing and application of clangd path mappings between client and server paths. It covers Unix and Windows path syntax, malformed mapping strings, first-match semantics, file URI rewriting, JSON value traversal, and JSON object key rewriting.

## Important APIs/Data Structures
- `parsePathMappings()` parses raw comma-separated `client=server` mappings into `PathMappings`.
- `PathMapping` stores `ClientPath`, `ServerPath`, and mapping `Direction`.
- `doPathMapping()` maps one URI string in a selected direction.
- `applyPathMappings()` recursively rewrites matching strings and object keys in JSON values.
- Local `Mapping` matcher compares parsed client/server paths.
- Helpers `failedParse()` and `mapsProperly()` centralize parse/error and URI mapping checks.

## Control Flow
Parsing tests verify invalid relative Windows/Unix paths, valid absolute drive/UNC/Unix paths, malformed delimiter cases, and multiple mappings. Direct mapping tests exercise no-match preservation, first-match behavior, substring rejection, outbound mapping, non-file URI preservation, case sensitivity, Windows normalization, and Windows-client-to-Unix-server interop. JSON application tests parse JSON payloads, apply mappings, and compare to expected JSON for nested values, arrays, outbound results, and object keys.

## Dependencies
The test depends on `PathMapping.h`, LLVM JSON support, gtest/gmock, and standard optional/string headers.

## Integration Points
Path mapping is used at LSP boundaries where client filesystem paths differ from server paths. These tests protect both individual URI mapping and full JSON payload rewriting for requests and responses.

## Risks
- Windows path normalization is represented using URI-style `/C:/...` expectations and may be sensitive to path canonicalization changes.
- Mapping only applies to file URIs and exact path-prefix boundaries; callers expecting substring or non-file mapping would be surprised.
- JSON key rewriting can affect edit maps such as `WorkspaceEdit.changes`, so ordering/collision behavior should be reviewed when changed.

## Test/Build Signals
Passing tests indicate path mapping parses valid specs, rejects malformed ones, preserves unmapped data, and rewrites all intended JSON locations in both directions.
