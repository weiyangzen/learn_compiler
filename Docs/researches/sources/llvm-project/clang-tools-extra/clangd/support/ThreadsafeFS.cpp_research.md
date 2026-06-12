# Research: sources/llvm-project/clang-tools-extra/clangd/support/ThreadsafeFS.cpp

## Purpose

Implements thread-safe filesystem views and a wrapper that marks selected files as volatile.

## Important APIs and Data Structures

`VolatileFileSystem`, `VolatileFile`, `ThreadsafeFS::view()`, and `RealThreadsafeFS::viewImpl()` are the important APIs.

## Control Flow

`RealThreadsafeFS` creates a real VFS view. `ThreadsafeFS::view()` returns a filesystem adjusted for a working directory. The volatile wrapper intercepts reads for matching files and forces fresh buffers when needed.

## Dependencies

Depends on `ThreadsafeFS.h`, logger, LLVM VFS, path utilities, small strings, and memory buffers.

## Integration Points

Integrated by parsing, config, and file-cache code that need per-request filesystem snapshots safe for concurrent use.

## Risks

Virtual filesystem layering can obscure path normalization bugs; volatile behavior must be applied narrowly to avoid defeating useful caching.

## Test and Build Signals

Signals are filesystem tests for CWD handling, concurrent views, volatile file reads, and real VFS interoperability.
