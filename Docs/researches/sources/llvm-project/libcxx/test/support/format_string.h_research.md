# Research: sources/llvm-project/libcxx/test/support/format_string.h

## Purpose
Provides a small printf-style string formatting helper for tests that need dynamic diagnostic strings without pulling in higher-level formatting facilities.

## Important APIs/data structures
`format_string_detail::format_string_imp` formats a varargs message into `std::string`. `GuardVAList` ensures `va_end` is called for active `va_list` instances. `unwrap(std::string&)` returns `c_str`, while the generic `unwrap` rejects class types. Public `format_string(fmt, args...)` forwards unwrapped arguments to the implementation.

## Control flow
The implementation first tries `vsnprintf` into a fixed 256-byte stack buffer using a copied `va_list`. If the result fits, it returns immediately. Otherwise it allocates the exact required buffer size plus terminator and formats again using the original `va_list`.

## Dependencies
Uses `<cstdio>`, `<string>`, `<memory>`, `<array>`, and `<cstdarg>`.

## Integration points
Used by filesystem and other test helpers to construct expected error strings while preserving C-style formatting compatibility.

## Risks
The generic unwrap statically rejects class arguments except `std::string`, so callers must pass C strings or scalar types. It depends on `vsnprintf` returning the required length for truncated output.

## Test/build signals
Runtime signals are formatted strings matching expected diagnostics. Build failures catch unsupported argument classes through the static assertion.
