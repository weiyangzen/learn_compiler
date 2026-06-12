# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.nonmembers/string.special/swap_noexcept.pass.cpp

## Purpose
This libc++ test validates the `noexcept` specification for nonmember string `swap`. It checks standard and libc++ extension behavior across allocator traits, especially `propagate_on_container_swap` and `is_always_equal`.

## Important APIs/Data Structures
The key expression is `noexcept(swap(std::declval<C&>(), std::declval<C&>()))` for several `basic_string` aliases. The file defines `some_alloc` with `propagate_on_container_swap = true` and `some_alloc2` with `propagate_on_container_swap = false` but `is_always_equal = true`. It also uses `test_allocator` under `_LIBCPP_VERSION`.

## Control Flow
`main` performs only compile-time `static_assert`s. It first verifies `std::string` swap is noexcept, then conditionally verifies libc++'s `test_allocator` extension. It checks `some_alloc` differently before and after C++14, reflecting the standard/library rules in the comments. In C++14-and-later, it also verifies that always-equal allocators permit a noexcept swap.

## Dependencies
The file includes `<string>`, `<utility>`, and `<cassert>`, plus `test_macros.h` and `test_allocator.h`. It is unsupported in C++03 and contains libc++-specific branches guarded by `_LIBCPP_VERSION`.

## Integration Points
This is the exception-specification companion to the behavioral nonmember swap test. It matters for generic code that conditionally enables stronger exception guarantees based on string swap's `noexcept` status.

## Risks
The high-risk area is standard-version-specific trait logic: a change can accidentally make swap too weakly or too strongly `noexcept`. Because all checks are compile-time, this file will not catch runtime content-swap bugs; those are covered by sibling swap reports.

## Test/Build Signals
The only pass signal is successful compilation of all applicable `static_assert`s. A failed assertion means the visible exception specification changed for the tested allocator trait combination.
