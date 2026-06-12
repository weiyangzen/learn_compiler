# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_ilist.h

## Purpose
Provides a generic intrusive doubly-linked list implementation for TSan internal node types.

## Important APIs/Data Structures
Important types are `INode` and template `IList<Base, Node, Elem>` with push, pop, remove, front/back, prev/next, size, empty, and queued operations.

## Control Flow
Each list has a sentinel node. Push links an element’s embedded `INode`; remove unlinks and clears it; pop helpers remove from ends; `ToElem` computes the owning object by offset from the embedded node.

## Dependencies
Depends only on sanitizer internal defs for `uptr` and debug checks.

## Integration Points
Used by TSan internals that need allocation-free list membership and may place one object into multiple lists via multiple `INode` fields.

## Risks
The implementation assumes objects are not copied while queued and that each embedded node belongs to at most one list at a time. `ToElem` uses pointer arithmetic on a null-derived member expression pattern.

## Test/Build Signals
Build signal is template instantiation in users. Runtime signal is debug checks catching double-queue/remove misuse.
