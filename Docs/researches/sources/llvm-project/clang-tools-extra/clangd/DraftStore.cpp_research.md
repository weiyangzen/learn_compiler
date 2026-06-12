# Research: sources/llvm-project/clang-tools-extra/clangd/DraftStore.cpp

## Purpose
Implements the open-document draft store, version incrementing, and conversion of drafts into an in-memory LLVM VFS.

## Important APIs and Data Structures
`increment()` advances a numeric suffix or appends one. `updateVersion()` accepts explicit versions or auto-increments. `SharedStringBuffer` is a `MemoryBuffer` that shares ownership of draft content. Store methods lock `Mutex` around all access to `Drafts`.

## Control Flow
`addDraft()` locks, creates or finds the draft entry, updates its version, records current time, stores contents in a shared string, and returns the version. `removeDraft()` erases the entry. `getDraft()` and `getActiveFiles()` return copies of stored metadata/path names. `asVFS()` builds an `InMemoryFileSystem` snapshot by adding each draft with its stored mtime and shared buffer.

## Dependencies
Uses LLVM VFS, `StringExtras` for digit checks, clangd logging for version regressions, memory buffers, and standard time/shared-pointer facilities.

## Integration Points
Provides the in-memory file layer consumed by clangd parsing, preamble building, and other components that need unsaved editor text.

## Risks
Auto-versioning is string-based and only increments the final numeric suffix. Explicit versions lower than or equal to current are logged but accepted. The memory buffer requires null-terminated string storage, satisfied by `std::string`.

## Test and Build Signals
Tests should assert auto-version transitions, explicit version logging/acceptance behavior, VFS snapshot correctness, and removal of closed drafts.
