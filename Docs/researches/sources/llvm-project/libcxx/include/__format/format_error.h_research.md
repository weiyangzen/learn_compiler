# Research: sources/llvm-project/libcxx/include/__format/format_error.h

## Purpose
This header defines the standard `std::format_error` exception type and libc++'s internal throw helper for reporting invalid format strings or invalid dynamic formatting state.

## Important APIs/Data Structures
- `std::format_error` derives from `std::runtime_error` and provides string and C-string constructors.
- `std::__throw_format_error(const char*)` either throws `format_error` or aborts with a verbose message when exceptions are disabled.
- The class is exported from the ABI and wrapped in explicit ABI annotations.

## Control Flow
Callers report an error by calling `__throw_format_error`. In exception-enabled builds it throws `format_error` with the supplied message. In no-exceptions builds it calls `_LIBCPP_VERBOSE_ABORT`, making the failure terminal while preserving the diagnostic string.

## Dependencies
The file depends on libc++ config, `stdexcept`, and verbose abort support. It is active for C++20 and later.

## Integration Points
Every parser and formatter helper in this group uses `__throw_format_error` for invalid replacement fields, argument indexing errors, invalid format specifiers, and unsupported runtime cases.

## Risks
Exception/no-exception behavior differs sharply. Message text is user-visible in tests, so wording changes can break diagnostics. ABI annotations and virtual destructor behavior must remain compatible with libc++ exception type rules.

## Test/Build Signals
Tests should cover construction, copying, catching as `format_error` and `runtime_error`, invalid format string diagnostics, and no-exceptions build behavior where available.
