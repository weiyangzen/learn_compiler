# Research: sources/gcc/libstdc++-v3/include/bits/stdexcept_except.h

## Purpose

This header defines the exception class hierarchy used by `<stdexcept>`, including `logic_error`, `runtime_error`, and their standard derived classes. It also contains ABI-adaptation machinery that lets exception objects carry message strings compatibly across old and new libstdc++ string ABIs, including new constexpr-exception support paths.

## Important APIs/data structures

- ABI bridge string types:
  - `__cow_string` emulates the old copy-on-write string representation when the new C++11 ABI is active.
  - `__sso_string` emulates the new small-string-optimized layout when the old ABI is active.
  - `__cow_constexpr_string` adds constexpr-aware behavior for newer exception support, using `if consteval` to either allocate a real `std::string` or call out-of-line COW helpers.
- Exception classes:
  - `logic_error`, `domain_error`, `invalid_argument`, `length_error`, `out_of_range`
  - `runtime_error`, `overflow_error`, `underflow_error`
- Both base classes (`logic_error` and `runtime_error`) store their messages in `__cow_string _M_msg` and implement `what()` by returning `_M_msg.c_str()`.

## Control flow

The header’s major logic is preprocessor-driven:

1. It decides which ABI bridge types are needed based on `_GLIBCXX_USE_DUAL_ABI` and `_GLIBCXX_USE_CXX11_ABI`.
2. For newer constexpr-exception support, `__cow_constexpr_string` uses `if consteval` to choose between compile-time-friendly heap allocation of a `std::string` and runtime calls to exported old-ABI helper symbols.
3. The exception classes are then declared using either inline constexpr-friendly definitions or traditional out-of-line declarations, depending on `__cpp_lib_constexpr_exceptions`.

At runtime, behavior is simple: constructors capture the message, derived classes forward to their bases, and `what()` returns the stored C string. The complexity is mostly in preserving ABI and constexpr semantics rather than in exception-class logic.

## Dependencies

- `<exception>` for the `std::exception` base class.
- `<string>` for message storage and ABI bridging.
- Numerous libstdc++ ABI/config macros from surrounding headers and build configuration.
- In constexpr-enabled modes, extern "C" helper symbols under `std::__detail` that implement legacy COW-string operations out of line.

## Integration points

- This file backs `<stdexcept>` and is consumed by all standard-library components that construct these exception types.
- It is tightly coupled to `bits/stdexcept_throw*.h`, which declare and define helper functions like `__throw_logic_error` that instantiate these classes.
- The ABI bridge types are integration glue between old and new `std::string` representations, allowing exception objects to preserve message compatibility across ABI boundaries.

## Risks

- ABI compatibility is the dominant risk. The bridge structs and mangled helper symbols must exactly match the runtime library’s expectations.
- The constexpr-exception path adds dual semantics (`if consteval` versus runtime helper calls), which increases the chance of mode-specific bugs.
- Exception-copy semantics vary with ABI macros and language mode; regressions here could surface as ODR or binary-compatibility failures rather than obvious source errors.
- The file assumes that the inline `what()` implementation and the underlying bridge string always remain valid for the exception object lifetime.

## Test/build signals

- Build signal: this header is sensitive to `_GLIBCXX_USE_DUAL_ABI`, `_GLIBCXX_USE_CXX11_ABI`, and `__cpp_lib_constexpr_exceptions`; test coverage needs all major macro combinations that libstdc++ supports.
- ABI signal: exception messages should remain stable when code compiled with different ABI modes crosses library boundaries.
- Behavioral signal: derived exception construction, copy/move operations, and `what()` output should be validated in both traditional and constexpr-enabled modes.
