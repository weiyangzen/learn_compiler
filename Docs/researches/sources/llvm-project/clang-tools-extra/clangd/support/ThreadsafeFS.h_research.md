# Research: sources/llvm-project/clang-tools-extra/clangd/support/ThreadsafeFS.h

## Purpose

Declares clangd's abstraction for obtaining thread-safe virtual filesystem views.

## Important APIs and Data Structures

`ThreadsafeFS`, `ThreadsafeFS::view()`, `viewImpl()`, and `RealThreadsafeFS` are the key APIs.

## Control Flow

Callers ask for a VFS view, optionally rooted at a current working directory, then use LLVM VFS APIs through the returned intrusive pointer.

## Dependencies

Depends on clangd path helpers and LLVM intrusive pointers/VFS.

## Integration Points

Used by AST building, config loading, file caching, and refactors that read files outside the current buffer.

## Risks

Implementations must return filesystem objects safe for concurrent clangd operations and correctly handle relative paths.

## Test and Build Signals

Signals are compile coverage and tests using real and fake VFS implementations.
