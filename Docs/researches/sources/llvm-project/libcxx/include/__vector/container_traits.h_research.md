# Research: sources/llvm-project/libcxx/include/__vector/container_traits.h

## Purpose
Specializes libc++ internal container traits for `std::vector`.

## Important APIs/Data Structures
`__container_traits<vector<T, Alloc>>` publishes relocation/exception-related trait information derived from allocator and element properties.

## Control Flow
The specialization computes trait booleans at compile time, combining allocator traits with element construction properties.

## Dependencies
Includes vector forward declarations, allocator traits, generic container traits, disjunction, and nothrow constructibility traits.

## Integration Points
Consumed by generic container algorithms and ABI/relocation machinery that need vector-specific capabilities without including the full vector definition.

## Risks
Trait answers affect optimization and exception guarantees. Overstating relocatability or nothrow construction would lead to incorrect container behavior.

## Test/Build Signals
Compile tests should validate trait values for trivial/non-trivial element types and allocators with different propagation/nothrow properties.
