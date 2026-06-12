# Research: sources/llvm-project/clang-tools-extra/clangd/FileDistance.h

## Purpose
Declares file, URI, and scope proximity scorers used to rank symbols by closeness to a source file or query scope.

## Important APIs and Data Structures
`FileDistanceOptions` controls up/down/include costs and root down-traversal. `SourceParams` stores base cost and maximum up traversals. `FileDistance` computes path distance with memoization. `URIDistance` adapts file distances to URI schemes. `ScopeDistance` maps C++ scopes to path-like strings.

## Control Flow
Callers construct a distance object with source anchors and repeatedly call `distance()` for candidate paths, URIs, or scopes. The objects cache intermediate results for reuse.

## Dependencies
Uses LLVM string maps, dense maps, hash codes, string refs, and arrays.

## Integration Points
Feeds symbol relevance and completion ranking, where files near the main file, main header, includes, or current scope should score better.

## Risks
The metric is intentionally simplistic and ignores semantic roots. Hash-only cache keys can theoretically collide. URI conversion only considers sources mappable into the queried URI scheme.

## Test and Build Signals
Tests should cover canonicalization, asymmetric costs, max-up traversal limits, root traversal policy, URI scheme caching, and scope preference behavior.
