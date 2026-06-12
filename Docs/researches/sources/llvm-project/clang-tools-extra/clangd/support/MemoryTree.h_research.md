# Research: sources/llvm-project/clang-tools-extra/clangd/support/MemoryTree.h

## Purpose

Declares a tree-shaped structure for reporting memory usage and labels into clangd tracing.

## Important APIs and Data Structures

`MemoryTree` stores `Size`, optional `DetailAlloc`, and `Children`; `addUsage()` and `record()` are the important APIs.

## Control Flow

Callers accumulate bytes into nodes and children, then call `record()` to emit the hierarchy as a trace metric.

## Dependencies

Depends on clangd `Trace`, LLVM dense maps/string refs/bump allocator, and STL containers.

## Integration Points

Used by indexing and other subsystems that expose memory breakdowns in diagnostics or trace output.

## Risks

StringRef child names must live in the allocator or another stable store; otherwise tree keys can dangle.

## Test and Build Signals

Signals are compile coverage from memory-reporting users and trace tests validating emitted metric labels/details.
