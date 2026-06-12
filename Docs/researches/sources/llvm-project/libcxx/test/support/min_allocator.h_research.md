# Research: sources/llvm-project/libcxx/test/support/min_allocator.h

## Purpose
Collects minimal and adversarial allocator fixtures for testing allocator-aware containers, allocator traits, fancy pointers, constexpr allocation, and corner-case allocator contracts.

## Important APIs/Data Structures
Major fixtures include `bare_allocator`, `no_default_allocator`, `malloc_allocator`, C++03-style construct allocators, `min_pointer`, `min_allocator`, `complete_type_allocator`, `explicit_allocator`, `unaligned_allocator`, `safe_allocator`, and `tiny_size_allocator`.

## Control Flow
Allocators delegate to `operator new`, `malloc`, or `std::allocator`. Some track outstanding allocation counts or memset storage on allocate/deallocate. `min_pointer` implements pointer arithmetic and comparisons while hiding the raw pointer behind a fancy pointer type.

## Dependencies
Depends on allocator, memory, type-traits, C library allocation headers, and `test_macros.h`.

## Integration Points
Container tests use these types to validate allocator rebinding, pointer traits, incomplete-type constraints, explicit allocator conversion, max-size handling, and constexpr container paths.

## Risks
Static counters in `malloc_allocator_base` can leak state across tests if not reset. `unaligned_allocator` is only valid for alignment-one types. Fancy pointer behavior can expose incorrect `std::to_address` or allocator-traits assumptions.

## Test/Build Signals
Most validation is via downstream compile-time and runtime container tests; assertions catch leaks and invalid allocation sizes.
