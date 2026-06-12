# Research: sources/llvm-project/clang-tools-extra/clangd/FileDistance.cpp

## Purpose
Implements memoized proximity scoring for paths, URI bodies, and C++ scopes.

## Important APIs and Data Structures
`canonicalize()` converts paths to slash-rooted POSIX-like form. `FileDistance::Cache` maps path hashes to costs. Constructor-local `DownEdges` records parent-child relationships from source anchors. `URIDistance::ByScheme` lazily stores one `FileDistance` per URI scheme. `scopeToPath()` maps `na::nb::` to `/na/nb`.

## Control Flow
`FileDistance` construction walks each source upward, assigning best up-traversal costs and recording down edges, then breadth-first propagates improved parent-to-child costs. `distance()` walks a query upward until it finds a known ancestor, then caches costs while walking back down. `URIDistance::distance()` parses a URI, creates the scheme-specific file distance if needed, and queries the URI body. `ScopeDistance` builds weighted sources from query scopes.

## Dependencies
Uses clangd `URI`, logging, LLVM string/path utilities, reverse iteration, and queues.

## Integration Points
Used by relevance scoring for indexed symbols and scope-sensitive ranking. URI support lets symbol locations be compared without resolving every URI to a local path first.

## Risks
`AllowDownTraversalFromRoot=false` can make otherwise reachable paths unreachable. Bad URIs log and return `Unreachable`. Preferred/global scope costs are policy-heavy and may affect ranking subtly.

## Test and Build Signals
Tests should validate example distances, cache reuse, scheme-specific URI source mapping, unparseable URI handling, and global-scope penalties.
