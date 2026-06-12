# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/DraftStoreTests.cpp

## Purpose
This file is a focused unit test for clangd's `DraftStore`, the in-memory holder for open document contents and versions. It verifies that adding a draft stores both version and text, that an empty incoming version is converted into an incremented numeric version, that no-op content updates still advance the version, and that explicitly supplied versions can move backwards.

## Important APIs/Data Structures
- `DraftStore`: constructed empty and exercised through `addDraft()` and `getDraft()`.
- `Path`: used for the tested file key (`foo.cpp`).
- Draft records returned by `getDraft()`: expected to expose `Version` and optional `Contents`.
- GoogleTest assertions: `EXPECT_EQ` validates returned version strings and persisted contents.

## Control Flow
The single `TEST(DraftStore, Versions)` creates a store, adds `foo.cpp` with explicit version `"25"` and empty contents, then reads it back. It then calls `addDraft()` with an empty version and contents `"x"`, expecting auto-generated version `"26"`, repeats the same content as a no-op update expecting `"27"`, and finally supplies explicit version `"7"` with new contents `"y"` to prove the store does not enforce monotonic versions.

## Dependencies
The file includes only `DraftStore.h`, `gmock/gmock.h`, and `gtest/gtest.h`. It depends on clangd's path and draft abstractions through `DraftStore.h`; there are no filesystem, AST, or index dependencies.

## Integration Points
`DraftStore` backs LSP document lifecycle behavior where clients send `didOpen` and `didChange` events with versioned text. These tests document how clangd interprets missing version strings and how downstream consumers should expect `getDraft()` to report stored contents.

## Risks
Version semantics are intentionally permissive: clients may send empty or backwards versions, and clangd preserves or synthesizes them rather than rejecting updates. Code that assumes numeric monotonicity outside `DraftStore` can break. The no-op change advancing the version is also an important behavioral contract for cache invalidation.

## Test/Build Signals
This is a small `clangd` unit test built into the clangd unittest binary. Passing the `DraftStore.Versions` test confirms basic version/content persistence and auto-increment behavior.
