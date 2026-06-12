# Research: sources/llvm-project/libcxx/test/libcxx-03/depr/depr.default.allocator/allocator.members/max_size.cxx20.pass.cpp

## Purpose
This file checks libc++ keeps the deprecated `std::allocator<T>::max_size()` member available in pre-C++20 modes and that its result is bounded by the allocator value type size. It belongs to the deprecated-library compatibility portion of the requested subset.

Source intent cues:
- <memory>
- allocator:
- size_type max_size() const throw();
- Removed in C++20, deprecated in C++17.

## Important APIs/Data Structures
- standard API references: `std::allocator`, `std::size_t`, `std::numeric_limits`.
- local functions/helpers: `main`, `assert`.

Observed includes:
- `memory`
- `limits`
- `cstddef`
- `cassert`
- `test_macros.h`

## Control Flow
Runtime control enters `main`, then local helper functions such as `main`, `assert` build representative values and rely on assertions/static assertions to pin the expected behavior.

## Dependencies
Included headers/local helpers: `memory`, `limits`, `cstddef`, `cassert`, `test_macros.h`.
Lit directives and feature gates: `// REQUIRES: c++03 || c++11 || c++14 || c++17` `// ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_DISABLE_DEPRECATION_WARNINGS`.

## Integration Points
Integrates with the libc++ lit suite for deprecated-library compatibility; it is intended to run against the frozen C++03 header implementation while still covering ABI or compatibility behavior used by newer dialects where gated.

## Risks
- lit feature gating must stay aligned with platform, ABI, hardening, exception, and threading support.

## Test/Build Signals
This is a runtime pass test: success means the executable returns normally and all assertions hold. Assertion/static assertion count observed in the source: `1`.

Lit/source directives:
- // REQUIRES: c++03 || c++11 || c++14 || c++17
- // ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_DISABLE_DEPRECATION_WARNINGS
