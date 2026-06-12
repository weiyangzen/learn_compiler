# Research: sources/llvm-project/libcxx/test/libcxx/containers/views/views.span/span.sub/assert.subspan.pass.cpp

## Purpose
Checks `std::span::subspan` hardening for invalid offsets and offset-plus-count ranges.

## Important APIs/Data Structures
Important APIs and data structures include `std::span`, `std::array`. Backing arrays or ranges are used only to create spans with known sizes.

## Control Flow
Control flow consists of scoped `main` cases that construct dynamic and/or static-extent spans, then call the target constructor, accessor, or subview operation with invalid bounds. `TEST_LIBCPP_ASSERT_FAILURE` verifies the assertion path and message.

## Dependencies
Depends on `<array>`, `<span>`, `<cstddef>`, `"check_assertion.h"` and the libc++ assertion harness when runtime hardening is tested.

## Integration Points
The file sits in libc++ span tests and is selected by lit only for dialects and hardening modes in its directives. It complements standard conformance tests by checking libc++ implementation assertions and diagnostics.

## Risks
The tests are intentionally implementation-sensitive: diagnostic strings, hardening mode availability, and static-vs-dynamic extent wording can change independently of the C++ standard. Runtime cases also must avoid compile-time constraints that would prevent the assertion path from being tested. Expected assertion messages include: `span<T, N>::subspan(offset, count): offset + count out of range`; `span<T, N>::subspan(offset, count): offset out of range`; `span<T>::subspan(offset, count): offset + count out of range`; `span<T>::subspan(offset, count): offset out of range`; `span<T>::subspan<Offset, Count>(): Offset + Count out of range`; ... .

## Test/Build Signals
This is a libc++ `.pass.cpp` test; successful compilation and normal process exit are the success signal unless assertion death checks are expected. Lit directives present: UNSUPPORTED: c++03, c++11, c++14, c++17; REQUIRES: has-unix-headers; UNSUPPORTED: libcpp-hardening-mode=none; XFAIL: libcpp-hardening-mode=debug && availability-verbose_abort-missing.
