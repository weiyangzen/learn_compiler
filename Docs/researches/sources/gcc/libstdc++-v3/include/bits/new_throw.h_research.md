# Research: sources/gcc/libstdc++-v3/include/bits/new_throw.h

## Purpose
`bits/new_throw.h` centralizes the helper functions that report allocation failures. Other libstdc++ internals call these helpers instead of constructing and throwing allocation exceptions directly.

## Important APIs/Data Structures
- `std::__throw_bad_alloc()`.
- `std::__throw_bad_array_new_length()`.
- Conditional inline constexpr throwing definitions in hosted, exception-enabled, post-C++23 builds with constexpr exception support.
- Fallback noreturn declarations for older or non-constexpr-exception configurations.

## Control Flow
- The header first decides whether hosted mode and exception support are available.
- In the newest supported configuration, the helpers are inline constexpr functions that simply `throw bad_alloc()` or `throw bad_array_new_length()`.
- Otherwise, only declarations are provided and the real definitions live elsewhere in the runtime library.
- In freestanding or non-hosted configurations, the helpers may be unavailable entirely.

## Dependencies
- `bits/c++config.h` and `bits/exception_defines.h`.
- `bits/new_except.h` only when constexpr inline throwing helpers are enabled.

## Integration Points
- Used by allocators and PMR code for overflow and allocation-limit failure paths.
- Provides a stable internal call surface so headers like `new_allocator.h` do not need to spell exception-construction policy themselves.
- Sits on the boundary between header-only templates and runtime-library exception machinery.

## Risks
- Hosted/freestanding and exceptions/no-exceptions combinations make this header configuration-sensitive.
- Changing when the helpers are inline versus out-of-line can affect codegen and ABI expectations in subtle ways.
- Any mismatch with `bad_alloc`/`bad_array_new_length` availability or semantics breaks allocator failure handling widely.

## Test/Build Signals
- Allocation overflow tests in allocator code should reach `__throw_bad_array_new_length`.
- Out-of-memory simulation or symbol checks validate the presence of `__throw_bad_alloc`.
- Standard-mode coverage matters because the inline constexpr path only activates under very new language/feature combinations.
