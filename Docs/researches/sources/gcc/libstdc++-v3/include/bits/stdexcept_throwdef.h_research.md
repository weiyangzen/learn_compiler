# Research: sources/gcc/libstdc++-v3/include/bits/stdexcept_throwdef.h

## Purpose

This header provides the constexpr-capable definitions of libstdc++’s internal stdexcept throw helpers for modern hosted C++ builds. It is used when the library can support `if consteval` exception construction semantics and still preserve existing runtime ABI entry points.

## Important APIs/data structures

- `std::__detail` contains `extern "C"` declarations for the runtime entry points with mangled symbol names corresponding to the traditional throw helpers.
- Public internal helper functions defined here include:
  - `__throw_logic_error`
  - `__throw_domain_error`
  - `__throw_invalid_argument`
  - `__throw_length_error`
  - `__throw_out_of_range`
  - `__throw_out_of_range_fmt`
  - `__throw_runtime_error`
  - `__throw_overflow_error`
  - `__throw_underflow_error`
- Each helper is marked `[[noreturn]]`, `__always_inline__`, `__cold__`, and `constexpr`.

## Control flow

Each helper follows the same runtime/constant-evaluation split:

1. If the call occurs in constant evaluation (`if consteval`), it directly throws the corresponding standard exception object, e.g. `throw logic_error(__s);`.
2. Otherwise it calls the matching out-of-line ABI symbol declared in `std::__detail`.

`__throw_out_of_range_fmt` is the only variadic template helper; in constant evaluation it throws a plain `out_of_range(__s)` without formatting, while at runtime it forwards the format string and arguments to the legacy formatted runtime function.

The whole header is itself guarded so these definitions only exist in the supported hosted/constexpr-exception configuration.

## Dependencies

- `bits/c++config.h` and `bits/exception_defines.h` for feature selection.
- The standard exception classes from `<stdexcept>` must already be visible when these inline definitions are instantiated.
- Runtime ABI symbols supplied elsewhere in libstdc++ for the non-constexpr path.

## Integration points

- Included through `bits/stdexcept_throw.h` after include-cycle management has ensured the exception class types are available.
- Provides the actual helper definitions used by internal library code in modern constexpr-exception mode.
- Maintains compatibility with old runtime entry points by forwarding to fixed ABI symbols outside constant evaluation.

## Risks

- The split between `if consteval` and runtime symbol calls must stay behaviorally aligned; otherwise compile-time and runtime code can diverge in subtle ways.
- The use of hard-coded mangled symbol names makes this file ABI-sensitive and toolchain-sensitive.
- `__throw_out_of_range_fmt` intentionally degrades formatting in constant evaluation, which is a semantic compromise that downstream code must tolerate.

## Test/build signals

- Build signal: headers that use throw helpers in constant-evaluated contexts should compile only when the feature macros select this header.
- ABI signal: runtime linking must still resolve the legacy mangled helper symbols.
- Behavioral signal: tests should verify that constant-evaluated diagnostics can form the right exception types and that runtime calls still produce the expected throw behavior.
