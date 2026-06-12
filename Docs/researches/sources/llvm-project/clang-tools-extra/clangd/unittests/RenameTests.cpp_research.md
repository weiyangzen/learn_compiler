# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/RenameTests.cpp

## Purpose

This file is the main unit test suite for clangd rename behavior. It verifies local rename, cross-file rename through clangd's dynamic index, Objective-C selector rename, conflict detection, preparation/name validation, dirty-buffer handling, index/reference deduplication, and range-adjustment heuristics used when indexed references are mapped onto current file contents.

## Important APIs/Data Structures

- `rename(RenameInputs)` and `runRename(...)` are the core APIs under test. The tests exercise both direct refactoring calls and server-mediated rename.
- `RenameInputs`, `RenameOptions`, `RenameResult`, `FileEdits`, `SymbolRange`, and `RenameSymbolName` model rename requests and edit outputs.
- `Annotations` marks cursor points and expected replacement ranges in embedded source snippets.
- `TestTU`, `ParsedAST`, `MockFS`, `MockCompilationDatabase`, and `ClangdServer` build isolated ASTs and end-to-end clangd server scenarios.
- `Ref`, `RefSlab`, `FileSymbols`, and `SymbolIndex` simulate external index references for cross-file rename.
- Helpers include `createOverlay`, `getVFSFromAST`, `refWithRange`, `buildRefSlab`, `applyEdits`, `expectedResult`, and `symbolRanges`.

## Control Flow

The local rename tests build a `TestTU` from annotated source, run rename at every marked cursor, and compare returned local/global edits with the marked ranges after applying replacements. The `Renameable` table drives many positive and negative cases, checking supported symbol kinds, invalid names, conflicts, Objective-C selector arity, keywords, same-name renames, anonymous namespaces, macros, system headers, protobuf-generated headers, and overloaded symbols.

Cross-file tests construct small in-memory projects with headers, source files, and dynamic indexes. They add files to `ClangdServer`, wait for the index to be ready, run `runRename`, then compare edited file contents for all affected paths. Several tests provide custom `SymbolIndex` implementations to simulate pagination, duplicated references, and stale or dirty files.

The range-adjustment tests feed indexed ranges and draft-code ranges into `adjustRenameRanges`, `getMappedRanges`, and `renameRangeAdjustmentCost`, checking when line/column shifts are accepted and when ambiguous or distant matches are rejected.

## Dependencies

The file depends on clangd refactoring and server test support: `refactor/Rename.h`, `ClangdServer.h`, `SyncAPI.h`, `TestFS.h`, `TestTU.h`, `index/Ref.h`, and `support/TestTracer.h`. It also uses LLVM virtual filesystems and `clang::tooling::Replacement` application. gtest/gmock matchers are used heavily for file edit maps, diagnostics, and metrics.

## Integration Points

The suite connects rename to clangd's AST, VFS overlays, dynamic symbol index, external reference slabs, LSP text edits, Objective-C parsing, and tracing metrics such as `rename_files` and invalid-name counters. It is an integration guard for interactions between main-file AST references and index-provided global references, especially where dirty buffers must override on-disk content.

## Risks

- The test coverage is broad but mostly table-driven; subtle missing cases may be hidden if annotations do not distinguish declaration/reference categories that matter to clients.
- Cross-file rename depends on dynamic-index readiness and VFS path normalization; behavior can diverge on case-insensitive filesystems, which the suite handles with a platform conditional.
- Range adjustment heuristics are intentionally approximate, so accepted/rejected mappings encode policy choices that can regress when tokenization or source-range modeling changes.
- Objective-C selector rename is sensitive to colon counts and split selector pieces.

## Test/Build Signals

This file is built into the clangd unit test binary. Passing tests signal that `rename`, `prepareRename`, edit construction, cross-file index integration, dirty-buffer lookup, and range-mapping heuristics still satisfy the expected rename contract. Failures usually point to refactoring behavior, symbol index integration, source range conversion, or clang AST/source-location changes.
