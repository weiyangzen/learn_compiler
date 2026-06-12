# Research: sources/llvm-project/libcxx/test/std/utilities/expected/expected.expected/ctor/ctor.copy.pass.cpp

## Purpose
This libc++ conformance test covers copy construction for `std::expected<T, E>`. It verifies copy constructor availability, triviality/noexcept traits, and copying from value and error states. The leading specification comments summarize the standard surface under test: constexpr expected(const expected& rhs); Effects: If rhs.has_value() is true, direct-non-list-initializes val with *rhs. Otherwise, direct-non-list-initializes unex with rhs.error(). Postconditions: rhs.has_value() == this->has_value(). Throws: Any exception thrown by the initialization of val or unex. Remarks: This constructor is defined as deleted unless - is_copy_constructible_v<T> is true and - is_copy_constructible_v<E> is true. This constructor is trivial if - is_trivially_copy_constructible_v<T> is true and

## Important APIs/Data Structures
- Primary library surface: `std::expected<T, E>`, focused on the `ctor` test area.
- Standard APIs and traits referenced in the file include `expected`, `is_copy_constructible_v`, `is_same_v`, `unexpect`.
- Local helper types/concepts: `NonCopyable`, `CopyableNonTrivial`, `Any`, `Throwing`. These helpers encode deleted operations, throwing operations, conversion behavior, ADL swap, or value-category probes.
- Test functions/scopes: `test`, `testException`, `main`.

## Control Flow
`static_assert` blocks first validate constraints, explicitness, traits, and overload participation (12 checks). `test()` then constructs representative objects and uses runtime `assert` checks for observable state (13 checks). A `testException()` path is guarded for exception-enabled builds and verifies propagation or rollback when a constructor or assignment throws. Constructor tests are organized around compile-time participation checks followed by concrete value/error construction scenarios.

## Dependencies
The test includes `<cassert>`, `<expected>`, `<type_traits>`, `<utility>`, `"test_macros.h"`, `"../../types.h"`. Shared libc++ helpers such as `../../types.h`, `test_macros.h`, `MoveOnly.h`, or `test_comparisons.h` are used only where explicitly included by this file.

## Integration Points
This file integrates with the libc++ lit test suite as a C++23-and-later `.pass.cpp` or `.compile.pass.cpp` check. It targets the implementation of `<expected>` and exercises overload resolution, exception specifications, constexpr evaluation, and observable value/error state transitions through the public API.

## Risks
Copy constructor or assignment participation must stay SFINAE-friendly for non-copyable payloads. Constructor overload sets can become ambiguous with tag types, `unexpected`, initializer lists, or value-like `U` arguments. Exception paths must preserve the original object or propagate `bad_expected_access`/constructor exceptions exactly as specified.

## Test/Build Signals
Lit directive: UNSUPPORTED: c++03, c++11, c++14, c++17, c++20 Signal density: 171 source lines, 12 compile-time checks, 13 runtime assertions. The core path is constexpr-friendly and is also enforced with `static_assert(test())`. A `main(int, char**)` entry point runs the same checks as a libc++ `.pass.cpp` test. Exception-specific checks are compiled out under `TEST_HAS_NO_EXCEPTIONS` when present.
