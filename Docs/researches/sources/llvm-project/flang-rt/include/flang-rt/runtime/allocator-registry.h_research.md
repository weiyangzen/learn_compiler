# Research: sources/llvm-project/flang-rt/include/flang-rt/runtime/allocator-registry.h

## Purpose

`allocator-registry.h` declares the runtime registry used to select allocation and deallocation functions by small descriptor-encoded allocator indexes.

## Important APIs/Data Structures

- `AllocFct` and `FreeFct` define allocator and deallocator callback signatures.
- `Allocator_t` stores one allocation/deallocation pair.
- `AllocatorRegistry` owns `Allocator_t allocators[MAX_ALLOCATOR]` and exposes `Register`, `GetAllocator`, and `GetDeallocator`.
- `allocatorRegistry` is the exported global registry.

## Control Flow

Construction initializes the default allocator slot to wrappers around `malloc` and `free`; device compilation uses device-friendly wrapper functions. Runtime code registers additional allocators and descriptors later map their encoded index to callbacks.

## Dependencies

It depends on Flang API attribute macros, allocator registry constants, C integer/stdlib headers, and descriptor code that stores allocator indexes in descriptor `extra` bits.

## Integration Points

`Descriptor::Allocate` and `Descriptor::Deallocate` use this registry when a descriptor's allocator index is not the default. Offload variable grouping macros make the global available in device builds.

## Risks

Only three descriptor bits are reserved, so `MAX_ALLOCATOR` is fixed at seven. Invalid or unregistered indexes can produce null callbacks unless implementation guards them. Host and device default wrappers differ slightly.

## Test/Build Signals

Build signals include successful host and device compilation. Runtime signals include default allocations working without registration and non-default descriptor allocations invoking registered callbacks.
