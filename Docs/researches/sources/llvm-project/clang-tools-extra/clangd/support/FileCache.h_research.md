# Research: sources/llvm-project/clang-tools-extra/clangd/support/FileCache.h

## Purpose

Declares the base class for synchronized, stat-based caches of parsed data loaded from one absolute file path.

## Important APIs and Data Structures

`FileCache`, protected `read()`, `path()`, and mutable metadata members `ValidTime`, `ModifiedTime`, and `Size` define the reusable cache contract.

## Control Flow

Derived classes store parsed values and call `read()` with a parse callback to update storage and a read callback to copy out the current value.

## Dependencies

Depends on clangd path and thread-safe filesystem abstractions, LLVM chrono, mutex, and optional.

## Integration Points

Integrated by clangd configuration/database readers that need live-but-throttled disk refreshes.

## Risks

Subclasses must be careful because parse/read callbacks execute while the mutex is held; long work or reentrant calls can block callers.

## Test and Build Signals

Signals are compile coverage for derived caches and tests around staleness windows and file metadata changes.
