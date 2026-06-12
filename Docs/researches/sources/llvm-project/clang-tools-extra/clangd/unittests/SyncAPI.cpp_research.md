# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/SyncAPI.cpp

## Purpose
This file implements synchronous wrappers around asynchronous clangd server and index APIs for tests. It lets unit tests call common server operations and immediately receive results or errors without hand-writing callbacks and synchronization.

## Important APIs/Data Structures
Important functions include `runAddDocument`, `runCodeComplete`, `runSignatureHelp`, `runLocateSymbolAt`, `runFindDocumentHighlights`, `runRename`, `runFormatFile`, `runSwitchHeaderSource`, `runCustomAction`, `runFuzzyFind`, and `getRefs`. Helper machinery uses `Notification`, optional result capture, `llvm::Expected`, `SymbolSlab::Builder`, `RefSlab::Builder`, `FuzzyFindRequest`, and `RefsRequest`.

## Control Flow
Each wrapper schedules an asynchronous clangd operation with a callback, captures the result into local storage, waits for a notification, then returns the captured value. Index wrappers call `fuzzyFind` or `refs` and accumulate callback results into slabs before returning them.

## Dependencies
The implementation depends on `SyncAPI.h`, `ClangdServer`, LSP protocol types, clangd index interfaces, cancellation/error support, and LLVM error utilities. It assumes the server/index callbacks will eventually run under the test scheduler.

## Integration Points
The file is shared by clangd unit tests that need deterministic access to server features such as completion, rename, formatting, symbol lookup, document highlights, and header/source switching. It bridges production asynchronous APIs to the synchronous style expected by gtest cases.

## Risks
The wrappers can deadlock if a callback is not invoked, and they can hide ordering bugs if tests over-rely on synchronous waiting. Result lifetime and optional capture must match the callback contract; missing error propagation can make failed async operations look like absent results.

## Test/Build Signals
Build signals are successful linkage against clangd server and index APIs. Runtime signals are indirect: tests using these wrappers should complete without hangs and should receive populated `Expected` results, symbol slabs, or reference slabs.
