# Research: sources/llvm-project/clang-tools-extra/clangd/PathMapping.h

## Purpose
This header declares support for remapping `file://` URIs in LSP messages between client and server path layouts. It exists for remote/container workflows where the client and clangd see the same files under different roots.

## Important APIs/Data Structures
`PathMapping` stores paired `ClientPath` and `ServerPath` URI bodies and a `Direction` enum. `PathMappings` is a vector of mappings. Public APIs are `parsePathMappings()`, `doPathMapping()`, `applyPathMappings()`, `createPathMappingTransport()`, and stream output for mappings.

## Control Flow
Command-line text is parsed into absolute client/server path pairs. Individual URI strings can be mapped in a selected direction, whole JSON values can be recursively rewritten, and a wrapping transport can apply the mapping automatically to inbound and outbound LSP messages.

## Dependencies
The header depends on LLVM string, JSON, error, and stream support, plus clangd `Transport` by forward declaration. It uses standard `optional`, `memory`, `string`, and `vector`.

## Integration Points
The transport wrapper sits between clangd's JSON/XPC transport and normal LSP message handlers. It remaps params/results while leaving handler code to operate on server paths and client-visible responses to use client paths.

## Risks
Mappings operate on URI bodies, not arbitrary filesystem paths, so callers must pass absolute paths that can be represented as file URI bodies. The first matching mapping wins, so ordering matters when roots overlap. Recursive JSON rewriting can affect any string or object key that looks like a matching `file://` URI.

## Test/Build Signals
Tests should cover POSIX and Windows absolute paths, malformed mapping pairs, overlapping roots, key/value JSON rewriting, inbound and outbound transport paths, invalid URI strings, and no-op non-file URIs. Build signals include `Transport` or LLVM JSON API changes.
