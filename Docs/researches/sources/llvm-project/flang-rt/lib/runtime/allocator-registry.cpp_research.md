# Research: sources/llvm-project/flang-rt/lib/runtime/allocator-registry.cpp

## Purpose

`allocator-registry.cpp` defines and implements the global allocator registry used by descriptors to select memory allocation strategies.

## Important APIs/Data Structures

The global `allocatorRegistry` is defined unless global variable definitions are suppressed. `AllocatorRegistry::Register`, `GetAllocator`, and `GetDeallocator` are implemented.

## Control Flow

Runtime startup or CUDA support registers allocator function pairs at non-default positions. Descriptor allocation asks the registry for an allocator/deallocator by position; device compilation returns malloc/free wrappers for the default allocator.

## Dependencies

It depends on `allocator-registry.h`, `terminator.h`, internal checks, and device wrapper functions declared in the registry header.

## Integration Points

Core descriptor allocation uses the default allocator, while CUDA registers pinned/device/managed/unified allocators into this registry.

## Risks

Registry positions are bounds-checked but overwritten without duplicate diagnostics. Missing allocator functions trip internal checks. Global definition suppression must be coordinated for device or special builds.

## Test/Build Signals

Build signals are one definition of `allocatorRegistry` and successful device/host compilation. Tests should cover registration, retrieval, invalid positions, CUDA allocator installation, and default allocator behavior on device builds.
