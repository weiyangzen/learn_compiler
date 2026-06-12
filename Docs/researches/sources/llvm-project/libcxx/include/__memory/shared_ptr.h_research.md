# Research: sources/llvm-project/libcxx/include/__memory/shared_ptr.h

## Purpose

Implements libc++'s `std::shared_ptr`, `std::weak_ptr`, `enable_shared_from_this`, `bad_weak_ptr`, shared ownership comparisons, casts, hashing, and the `make_shared`/`allocate_shared` families including C++20 array and for-overwrite forms.

## Important APIs/data structures

Key public APIs are `shared_ptr<T>`, `weak_ptr<T>`, `enable_shared_from_this<T>`, `make_shared`, `allocate_shared`, `make_shared_for_overwrite`, `allocate_shared_for_overwrite`, pointer casts, owner comparisons, `get_deleter`, atomic free functions for shared pointers, and `hash<shared_ptr<T>>`. Important internals include `__shared_ptr_pointer`, `__shared_ptr_emplace`, `__unbounded_array_control_block`, `__bounded_array_control_block`, deleter/allocator compatibility traits, and enable-shared wiring helpers.

## Control flow

Raw-pointer constructors first protect the incoming pointer with a `unique_ptr`, allocate a control block, construct it with the deleter and allocator, release the guard, and then attach `enable_shared_from_this` when applicable. Copy construction increments the shared count; move construction transfers the stored pointer and control block. Destruction releases the shared count, which later invokes control-block zero-shared and zero-weak callbacks. `allocate_shared` builds a combined object/control block, while array overloads allocate specialized blocks and construct elements with multidimensional uninitialized helpers.

## Dependencies

Depends on allocator traits, compressed pairs, pointer traits, uninitialized algorithms, `unique_ptr`, type traits, atomics, functional/hash support, compare utilities, and exception handling. It also relies on control-block primitives from libc++'s shared-count infrastructure and C++ version feature macros for array/atomic/owner-hash APIs.

## Integration points

This header is the ownership backbone consumed by `<memory>`, ostream inserters, container code that stores shared ownership, and PMR-aware allocator construction paths. It integrates with `enable_shared_from_this` by storing a weak self-reference and with `unique_ptr` by adopting its pointer/deleter during conversion.

## Risks

The highest-risk areas are reference-count lifetime ordering, allocator/deleter rebound correctness, array construction rollback, ABI-sensitive control block layout, and SFINAE constraints that decide which constructors participate. Any mistake can leak memory, double-delete, break incomplete-type use, or silently change overload resolution.

## Test/build signals

Build signals are successful libc++ header tests across C++03 through current modes, with and without exceptions, RTTI, aligned allocation, and C++20 arrays. Runtime tests should cover copy/move counts, weak lock failure throwing `bad_weak_ptr`, custom deleters and allocators, `enable_shared_from_this`, array initialization, casts, owner ordering, atomics, and conversion from `unique_ptr`.
