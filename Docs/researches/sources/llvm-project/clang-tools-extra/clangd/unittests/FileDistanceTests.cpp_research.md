# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/FileDistanceTests.cpp

## Purpose
This file tests clangd's proximity scoring for filesystem paths and C++ scopes. `FileDistance` scores candidate files relative to one or more source paths, and `ScopeDistance` scores symbol scopes relative to preferred scopes.

## Important APIs/Data Structures
- `FileDistance`: computes unsigned costs or `FileDistance::Unreachable` for path proximity.
- `FileDistanceOptions`: configures traversal behavior such as upward traversal limits and whether downward traversal from root is allowed.
- `SourceParams`: assigns source-specific costs.
- `URIDistance`: through URI-oriented cases, validates distance behavior for clangd URI strings.
- `ScopeDistance`: computes scope proximity for qualified names.
- `testPath()`: normalizes platform-specific test file paths.

## Control Flow
The path tests construct distance calculators with source roots and then query candidate paths. They check nearby files, parent/child traversal costs, bad or unmatched sources, URI-based matching, limits on upward traversal, and disallowing downward traversal from root except when a more specific source covers the candidate. The scope smoke test initializes preferred scopes including nested, global, and unrelated scopes, then compares relative distances to ensure exact scope is best, ancestors degrade progressively, descendants cost more than ancestors, and unrelated scopes have larger costs.

## Dependencies
The file includes `FileDistance.h`, `TestFS.h`, and GTest/GMock. It uses clangd path helpers and does not build ASTs or indexes.

## Integration Points
File and scope distance feed ranking decisions in clangd, especially code completion and symbol search. Proximity paths can boost symbols from nearby files, while scope distance boosts symbols from relevant namespaces.

## Risks
Distance values are ranking signals, so small cost changes can reorder completion or workspace-symbol results. Platform path normalization, URI scheme handling, and root traversal options are easy to regress. Treating paths as reachable from overly broad roots can overboost unrelated files.

## Test/Build Signals
The `FileDistanceTests.*`, `FileDistance.*`, and `ScopeDistance.Smoke` unit tests validate the expected proximity cost model and unreachable cases.
