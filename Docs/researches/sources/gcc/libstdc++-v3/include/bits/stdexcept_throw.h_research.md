# Research: sources/gcc/libstdc++-v3/include/bits/stdexcept_throw.h

## Purpose

This header is the coordination layer for libstdc++’s internal stdexcept throw helpers. Its job is not to define the exception classes themselves, but to select the correct declaration or definition strategy for functions like `__throw_logic_error` based on hostedness, exception support, language mode, and recursive inclusion from `<string>`.

## Important APIs/data structures

- It routes to two companion headers:
  - `bits/stdexcept_throwfwd.h` for forward declarations or fallback inline stubs.
  - `bits/stdexcept_throwdef.h` for constexpr-capable inline definitions.
- The key API surface is the family of internal throw helpers such as `__throw_logic_error`, `__throw_domain_error`, `__throw_invalid_argument`, `__throw_length_error`, `__throw_out_of_range`, `__throw_out_of_range_fmt`, `__throw_runtime_error`, `__throw_overflow_error`, and `__throw_underflow_error`.
- There are no classes here; the important state is the inclusion-control macros like `_GLIBCXX_STRING` and `__glibcxx_exc_in_string`.

## Control flow

This file is almost entirely preprocessor control flow:

1. In the C++26 constexpr-exception configuration (`_GLIBCXX_HOSTED`, exceptions enabled, post-C++23, and `__cpp_constexpr_exceptions >= 202411L`), it must break the cycle between `<string>` and `<stdexcept>`.
2. If `<string>` is already active or the recursive-inclusion sentinel indicates a second pass, it includes either the forward declarations or the inline definitions as appropriate.
3. If `<string>` has not yet been included, it includes `<string>`, relying on that header to complete the arrangement safely.
4. Outside that specialized mode, it simply includes `stdexcept_throwfwd.h`.

The practical effect is that other headers can call the throw helpers without needing to know whether the definitions come from a forward-declaration pass, a constexpr-inline-definition pass, or a non-constexpr legacy path.

## Dependencies

- `bits/c++config.h` for hosted/library configuration.
- `bits/exception_defines.h` for exception-related feature macros.
- Potentially `<string>` in the constexpr-exception recursive inclusion case.
- Companion internal headers `stdexcept_throwfwd.h` and `stdexcept_throwdef.h`.

## Integration points

- Included by internal headers that need throw helper declarations without directly depending on `<stdexcept>`.
- Forms the bridge between `<string>` and `<stdexcept>` in modern constexpr-exception builds.
- Ensures the throw helper family is visible to headers like `specfun.h` and many other libstdc++ internals.

## Risks

- The main risk is include-cycle handling. The logic depends on sentinel macros and inclusion order, so small preprocessor changes can create incomplete declarations or recursive include failures.
- The branching is tied to evolving C++26 constexpr exception support. Compiler feature-macro mismatches could easily select the wrong path.
- Because this file provides no direct runtime implementation, misconfiguration tends to appear as missing symbol/definition problems later in the build.

## Test/build signals

- Build signal: successful compilation of `<string>` and `<stdexcept>` together in the new constexpr-exception configuration is the primary health indicator.
- Configuration signal: the helper family must remain available in both hosted and fallback configurations, with correct linkage and no duplicate-definition errors.
