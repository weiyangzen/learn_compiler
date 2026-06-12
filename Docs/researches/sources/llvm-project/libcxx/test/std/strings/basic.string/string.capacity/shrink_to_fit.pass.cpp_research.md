# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.capacity/shrink_to_fit.pass.cpp

## Purpose
This test validates `basic_string::shrink_to_fit()`, ensuring it preserves content while making capacity no larger than the previous capacity and never smaller than `size()`.

## Important APIs/Data Structures
The helper records `capacity()`, copies the string, calls `shrink_to_fit()`, and checks equality, `capacity()`, libc++ `__invariants()`, and ASan string annotation state. It runs against default strings and allocator variants including `min_allocator` and `increasing_allocator`. The source comment identifies the exercised declaration as: `void shrink_to_fit(); // constexpr since C++20`.

## Control Flow
The test builds empty, short, and long strings, reserves capacity in selected cases, calls `shrink_to_fit`, and verifies the postconditions after each call. C++20 constexpr paths use the same helper where the operation is permitted.

## Dependencies
The file depends on `<cassert>`, `<string>`, `"asan_testing.h"`, `"increasing_allocator.h"`, `"min_allocator.h"`, `"test_macros.h"`. These provide `std::basic_string`, assertions, allocator/iterator fixtures, feature-test macros, and any operation-specific helpers used directly by this test.

## Integration Points
This test integrates with the libc++ string capacity test suite and guards the observable contract of `shrink_to_fit.pass.cpp` across standard strings and allocator-specialized `basic_string` instantiations. It also feeds implementation-specific confidence through invariant and ASan checks where present.

## Risks
The operation is non-binding in the standard, so the test checks relational guarantees instead of requiring a specific capacity. Implementation risk centers on SSO transitions, allocator-specific allocation behavior, and keeping null termination and ASan metadata valid after storage changes.

## Test/Build Signals
Build/test signals include C++20 constexpr helper coverage, compile-time `static_assert` checks, libc++ internal string invariant checks, ASan string annotation checks, `min_allocator` coverage, `safe_allocator` coverage. Runtime success is indicated by all `assert` checks passing under the libc++ test runner. Compile-time success is indicated by the type traits or constexpr `static_assert` expressions remaining valid in the gated language modes.
