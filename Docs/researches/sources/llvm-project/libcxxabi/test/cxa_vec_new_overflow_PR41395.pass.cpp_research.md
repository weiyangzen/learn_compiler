# Research: sources/llvm-project/libcxxabi/test/cxa_vec_new_overflow_PR41395.pass.cpp

## Purpose

This regression test verifies that `__cxa_vec_new`, `__cxa_vec_new2`, and `__cxa_vec_new3` detect allocation size overflow and throw `std::bad_array_new_length` before calling constructors or allocators.

## Important APIs and Data Structures

The test calls the vector-new ABI functions from `__cxxabiv1`. Dummy constructor, destructor, allocation, and deallocation callbacks all assert false if invoked. Helpers `check_mul_overflows` and `check_add_overflows` validate the test inputs.

## Control Flow

`test_overflow_in_multiplication` chooses an element count and size whose product overflows and invokes all three vector-new variants, expecting `std::bad_array_new_length`. `test_overflow_in_addition` chooses values where multiplication succeeds but adding array-cookie padding overflows, again expecting the same exception.

## Dependencies

The file requires exceptions, `<new>`, `<cstddef>`, and libcxxabi vector allocation entry points. Padding differs under `_LIBCXXABI_ARM_EHABI`.

## Integration Points

It exercises low-level array allocation support used by `new[]`, including cookie padding and custom allocator/deallocator variants.

## Risks

If overflow is checked after allocation size computation wraps, the runtime could allocate too little memory or call user callbacks unexpectedly. ARM EHABI padding differences must stay aligned with runtime layout.

## Test and Build Signals

Lit disables it under `no-exceptions` and marks built libraries before LLVM 9 as XFAIL. Passing means each overflow case throws `std::bad_array_new_length` and no dummy callback executes.
