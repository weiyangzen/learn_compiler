# Research: sources/llvm-project/flang-rt/include/flang-rt/runtime/memory.h

## Purpose

`memory.h` declares runtime allocation wrappers and lightweight ownership utilities used to avoid broad C++ runtime dependencies while still providing RAII-style memory management.

## Important APIs/Data Structures

- `AllocateMemoryOrCrash`, `ReallocateMemoryOrCrash`, and `FreeMemory` wrap raw allocation and diagnostics.
- `FreeMemoryAndNullify` frees and clears a pointer.
- `OwningPtr<A>` is a move-only unique-owner pointer that destroys `A` and releases storage with `FreeMemory`.
- `SizedNew<A>` and `New<A>` construct objects in runtime-allocated storage and return `OwningPtr`.
- `Allocator<A>` adapts runtime allocation to allocator-aware containers.

## Control Flow

Runtime code requests memory through wrappers that terminate on failure instead of returning null. `OwningPtr` transfers ownership on move, deletes the current object on reset/destruction, and can release ownership. Placement construction helpers allocate storage first, then construct objects in place.

## Dependencies

It depends on Flang API attributes, `Terminator`, assertions, memory type traits, and a minimal subset of standard utilities.

## Integration Points

Descriptors, file paths, pending async nodes, I/O messages, format temporaries, and many runtime helpers use these wrappers to keep allocation behavior consistent across host and offload-capable builds.

## Risks

`OwningPtr` is for single objects, not runtime-length arrays, and its deleter always calls the object destructor before `FreeMemory`. Allocation overflow checks are implementation-dependent. Device compilation requires all used operations to remain supported by the offload compiler.

## Test/Build Signals

Tests should cover allocation failure diagnostics, reallocation preservation, move/reset/release semantics, destructor invocation, allocator adapter use, and host/device compilation of ownership helpers.
