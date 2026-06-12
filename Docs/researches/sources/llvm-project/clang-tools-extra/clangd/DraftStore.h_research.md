# Research: sources/llvm-project/clang-tools-extra/clangd/DraftStore.h

## Purpose
Declares a thread-safe store for open editor documents and an adapter that exposes those drafts as a virtual filesystem overlay.

## Important APIs and Data Structures
`DraftStore::Draft` contains shared immutable contents and a string version. Public methods are `getDraft()`, `getActiveFiles()`, `addDraft()`, `removeDraft()`, and `asVFS()`. Internally `DraftAndTime` stores a draft and modification time in an `llvm::StringMap`.

## Control Flow
Clients add or replace drafts as LSP document changes arrive, query individual drafts or active paths, remove drafts when files close, and ask for a VFS snapshot for parsing or file reads.

## Dependencies
Uses clangd path types, LLVM `StringMap`, LLVM VFS, mutexes, optional values, strings, and vectors.

## Integration Points
Used by clangd server state to keep unsaved buffer contents visible to compiler invocations and other file-system consumers.

## Risks
Version strings are opaque and may come from clients; callers cannot assume numeric monotonicity unless they manage it. `asVFS()` returns a snapshot rather than a live view. Thread safety is provided at store boundaries, not for external mutation of paths or returned strings.

## Test and Build Signals
Tests should cover concurrent-safe add/get/remove, version assignment, active-file listing, and VFS reads returning draft contents instead of disk contents.
