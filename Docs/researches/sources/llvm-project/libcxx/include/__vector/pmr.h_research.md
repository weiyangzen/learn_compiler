# Research: sources/llvm-project/libcxx/include/__vector/pmr.h

## Purpose
Defines the polymorphic-memory-resource alias for vector.

## Important APIs/Data Structures
Inside `std::pmr`, `vector<T>` aliases `std::vector<T, polymorphic_allocator<T>>` with PMR availability annotations.

## Control Flow
No runtime flow; the alias substitutes the allocator type.

## Dependencies
Includes vector forward declaration and `polymorphic_allocator`.

## Integration Points
Public `<memory_resource>`/`<vector>` PMR integration for allocator-erased vector storage.

## Risks
Availability macros must match platform PMR support. The alias must stay in `std::pmr` and not require the full vector definition beyond forward declaration.

## Test/Build Signals
Compile tests should instantiate `pmr::vector<T>`, verify allocator type, and respect PMR availability gates.
