# Research: sources/llvm-project/libcxx/include/__memory/uses_allocator.h

## Purpose

Implements the `std::uses_allocator` type trait and variable template for detecting allocator-aware construction support.

## Important APIs/data structures

Defines `__has_allocator_type<T>`, `__uses_allocator<T, Alloc>`, `uses_allocator<T, Alloc>`, and C++17 `uses_allocator_v`. The trait is true when `T::allocator_type` exists and `Alloc` is convertible to it.

## Control flow

Trait detection first checks for a nested `allocator_type` with SFINAE. If absent, the result is false. If present, convertibility from the provided allocator type to `T::allocator_type` decides the final value.

## Dependencies

Depends on integral constants, convertibility traits, void detection, and libc++ version macros.

## Integration points

Consumed by allocator construction helpers, `polymorphic_allocator::construct`, pair construction logic, and allocator-aware containers when deciding whether to pass allocator arguments.

## Risks

False positives produce ill-formed allocator construction paths; false negatives omit allocator propagation into nested objects. The trait must handle incomplete and SFINAE-hostile types without hard errors.

## Test/build signals

Build signals are trait tests for types with no allocator, convertible allocator types, non-convertible allocator types, cv-qualified types, and `uses_allocator_v` availability in C++17 and later.
