# Research: sources/llvm-project/lld/Common/Memory.cpp

## Purpose
This file implements the common allocator registry behind lld's type-specific bump allocation helpers. It ensures each allocator specialization has one `SpecificAllocBase` instance per active linker context.

## Important APIs/Data Structures
`SpecificAllocBase::getOrCreate` takes a type tag, object size, alignment, and placement creator function. It indexes `context().instances`, allocates storage from `context().bAlloc` when absent, constructs the allocator instance in that storage, and returns the cached base pointer.

## Control Flow
Code using lld's `make<T>`/specific allocation path requests a per-type allocator. The first request for a tag creates the allocator inside the current context's bump allocator. Later requests reuse the existing instance. `CommonLinkerContext` explicitly destroys registered allocator instances during context teardown.

## Dependencies
The file depends on common memory declarations and the active common linker context. It uses LLVM allocation types indirectly through the context allocator.

## Integration Points
Symbol, chunk, and other linker objects across lld are allocated through this mechanism. `CommonLinkerContext.cpp` owns the lifetime of the `instances` map and calls destructors during context destruction.

## Risks
The active context must exist before allocation. Tag uniqueness is essential; collisions would reuse the wrong allocator type. Objects allocated from the bump allocator are generally not individually destroyed, so types must fit lld's lifetime model.

## Test/Build Signals
Repeated in-process lld invocation tests should catch stale allocator instances. Build signals include template/allocation API consistency with `Memory.h` and context lifetime code.
