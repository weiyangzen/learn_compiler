# Research: sources/llvm-project/libcxx/src/filesystem/format_string.h

## Purpose
Provides printf-style string formatting helpers for filesystem diagnostics.

## Important APIs/Data Structures
`detail::vformat_string` and `detail::format_string` with libc++ printf-format attributes.

## Control Flow
Formatting first attempts a stack buffer, then allocates/resizes a string for larger output, using `va_copy` and scope guards for safe varargs handling.

## Dependencies
Depends on array, cstdarg, cstdio, string, scope_guard, config/assert macros, and path format macros. Direct includes observed in the file include `__assert`, `__config`, `__utility/scope_guard.h`, `array`, `cstdarg`, `cstddef`, `cstdio`, `string`. Notable gates/macros include `_LIBCPP_ASSERT_INTERNAL`, `_LIBCPP_ATTRIBUTE_FORMAT`, `_LIBCPP_BEGIN_NAMESPACE_FILESYSTEM`, `_LIBCPP_END_NAMESPACE_FILESYSTEM`, `_LIBCPP_WIN32API`.

## Integration Points
Used by filesystem error reporting and filesystem_error message construction.

## Risks
Varargs lifetime and buffer sizing must be exact; Windows path character formatting needs the right macro format string.

## Test/Build Signals
Filesystem diagnostic tests and warning-free builds validate it.
