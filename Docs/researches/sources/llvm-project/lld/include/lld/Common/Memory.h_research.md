# Research: sources/llvm-project/lld/include/lld/Common/Memory.h

## Purpose
Declares arena-allocation helpers used for most long-lived linker objects.

## Important APIs/Data Structures
`SpecificAllocBase`, templated `SpecificAlloc<T>`, `getSpecificAllocSingleton`, `make<T>`, thread-local `getSpecificAllocSingletonThreadLocal`, `makeThreadLocal`, and `makeThreadLocalN` are the main APIs.

## Control Flow
`make` lazily obtains a per-type bump allocator from `CommonLinkerContext` and placement-news an object into it. Thread-local variants serve parallel initialization paths whose allocations outlive the parallel region.

## Dependencies
Depends on LLVM `SpecificBumpPtrAllocator`; context lookup is provided by the implementation through `SpecificAllocBase::getOrCreate`.

## Integration Points
Used pervasively for files, symbols, sections, synthetic sections, and other link-lifetime objects.

## Risks
Objects are bulk-freed with the context, so destructors are generally not run individually. Thread-local allocations require careful lifetime assumptions. Re-entry depends on context reset.

## Test/Build Signals
Full backend builds and repeated-link unit tests validate allocator integration. Memory sanitizer or leak-oriented tests can catch misuse.
