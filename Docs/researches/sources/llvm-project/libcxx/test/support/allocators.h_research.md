# Research: sources/llvm-project/libcxx/test/support/allocators.h

## Purpose
Defines allocator test fixtures that expose allocator propagation, construction, allocation, and deallocation behavior for container tests.

## Important APIs/Data Structures
For C++11+, `A1`, `A2`, and `A3` model allocators with ids and static tracking flags. `A1` tracks copy/move/allocation/deallocation and `max_size`; `A2` defines size/difference types and move-assignment propagation; `A3` defines copy-assignment/swap propagation plus custom `construct`, `destroy`, and `select_on_container_copy_construction`. `MaybePOCCAAllocator<T, bool>` toggles `propagate_on_container_copy_assignment`, with aliases `POCCAAllocator` and `NonPOCCAAllocator`.

## Control Flow
Allocator constructors and assignments update static flags. Allocation functions return deterministic pointer-like values or delegate to `std::allocator`. Equality compares allocator ids.

## Dependencies
Depends on `<cstddef>`, `<memory>`, `<new>`, `<type_traits>`, `<utility>`, and `test_macros.h`.

## Integration Points
Used by container tests to verify allocator traits and propagation paths without depending on production allocators.

## Risks
Some allocators return synthetic pointers, so they are for trait/dispatch tests, not real storage use. Static tracking flags are per allocator specialization and must be reset by tests when needed.

## Test/Build Signals
Header-only support gated to C++11+. Dependent tests verify flags and allocator ids after container operations.
