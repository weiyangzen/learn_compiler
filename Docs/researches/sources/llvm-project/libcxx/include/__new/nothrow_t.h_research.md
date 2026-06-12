# Research: sources/llvm-project/libcxx/include/__new/nothrow_t.h

## Purpose

Defines the standard `std::nothrow_t` tag and `std::nothrow` object used to select non-throwing allocation overloads.

## Important APIs/data structures

Provides empty explicit-constructor struct `nothrow_t` and exported constant object `nothrow`.

## Control flow

The tag has no runtime behavior; overload resolution selects `operator new(size_t, const nothrow_t&)` and related array/aligned forms.

## Dependencies

Depends on libc++ configuration and ABI export macros.

## Integration points

Consumed by global new/delete declarations and user code that requests null-returning allocation instead of `bad_alloc`.

## Risks

The exported object has ABI/linkage significance. Constructor explicitness prevents accidental conversion into nothrow overloads.

## Test/build signals

Build signals include overload-resolution tests and ABI/link checks. Runtime signals include nothrow allocation paths not throwing on failure.
