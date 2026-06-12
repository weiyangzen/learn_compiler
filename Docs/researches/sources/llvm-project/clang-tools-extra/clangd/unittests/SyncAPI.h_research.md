# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/SyncAPI.h

## Purpose
This header declares the synchronous test API implemented by `SyncAPI.cpp`. It exposes blocking convenience functions for common clangd server and symbol-index operations.

## Important APIs/Data Structures
The header declares wrappers returning `CodeCompleteResult`, `llvm::Expected<SignatureHelp>`, `llvm::Expected<std::vector<LocatedSymbol>>`, `llvm::Expected<std::vector<DocumentHighlight>>`, `llvm::Expected<RenameResult>`, `llvm::Expected<std::vector<TextEdit>>`, `llvm::Expected<std::optional<Path>>`, `SymbolSlab`, and `RefSlab`. It also forwards clangd protocol types such as `Position`, `Range`, `CodeCompleteOptions`, and `RenameOptions`.

## Control Flow
As a header, it has no runtime control flow beyond declaring the synchronous entry points. Tests include it, call the desired wrapper, and rely on the implementation to invoke asynchronous clangd APIs and wait for completion.

## Dependencies
It depends on `ClangdServer.h`, `Protocol.h`, `index/Index.h`, and `<optional>`. Those dependencies define server operations, LSP data structures, symbol-index requests, and result containers.

## Integration Points
The header is an integration boundary between many clangd unit tests and the asynchronous production server. It keeps tests independent from callback boilerplate while preserving the production API surface being exercised.

## Risks
Any production API signature change in `ClangdServer` or `SymbolIndex` requires this header and its implementation to be updated. Because the wrappers are broadly reused, a mismatch can break many unrelated tests at compile time.

## Test/Build Signals
The signal is successful compilation of tests including `SyncAPI.h` and successful linkage with `SyncAPI.cpp`. Failures usually appear as missing declarations, changed protocol/result types, or stale wrapper signatures.
