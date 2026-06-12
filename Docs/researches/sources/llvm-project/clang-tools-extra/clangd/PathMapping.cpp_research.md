# Research: sources/llvm-project/clang-tools-extra/clangd/PathMapping.cpp

## Purpose
This file implements client/server path remapping for `file://` URIs in LSP messages and wraps a `Transport` so the rest of clangd can operate using server-local paths.

## Important APIs/Data Structures
`doPathMapping()` maps a single URI string. `applyPathMappings()` recursively rewrites JSON object keys, object values, arrays, and strings. `PathMappingMessageHandler` rewrites inbound params/results before delegating. `PathMappingTransport` rewrites outbound notify/call/reply payloads and wraps the message loop. `parsePath()` normalizes POSIX or Windows absolute paths into URI bodies.

## Control Flow
For a single string, mapping first checks for `file://`, parses the URI, picks `From`/`To` based on direction, and replaces the first mapping whose path is a full root prefix. JSON mapping first rebuilds object keys with mapped names, then recursively maps values. Incoming notifications/calls/replies use `ClientToServer`; outgoing notifications/calls/replies use `ServerToClient`. `parsePathMappings()` splits comma-separated `client=server` pairs and validates both sides as absolute paths.

## Dependencies
The implementation depends on clangd `Transport`, `URI`, logging, LLVM path/error/JSON utilities, and standard tuple/optional/algorithm support. Windows paths are converted with LLVM path style helpers.

## Integration Points
`createPathMappingTransport()` composes with any existing transport. The wrapper affects all LSP params and successful results, including nested file URIs in arrays or object keys. Error payloads are not remapped because `reply()` only rewrites successful expected values.

## Risks
Only URI strings beginning with `file://` are considered; raw paths inside JSON are untouched. Object key remapping moves values into a new object, so duplicate mapped keys can collide with first-insertion semantics. Prefix matching requires the remainder to be empty or start with `/`, preventing partial component matches but making trailing-slash normalization important. Invalid URIs are silently ignored after consuming parse errors.

## Test/Build Signals
Tests should cover recursive JSON mapping, object-key collision behavior, client-to-server and server-to-client directions, Windows path conversion, relative-path rejection, root-boundary checks, invalid URI handling, and transport wrapper delegation. Build signals include `URI` parser or LLVM JSON object API changes.
