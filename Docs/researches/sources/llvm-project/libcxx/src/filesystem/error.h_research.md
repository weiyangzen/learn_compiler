# Research: sources/llvm-project/libcxx/src/filesystem/error.h

## Purpose
Provides private filesystem error handling helpers.

## Important APIs/Data Structures
`detail::capture_errno`, `detail::get_last_error`, `ErrorHandler<T>`, sentinel helpers for unsupported file time, and reporting helpers that throw or assign error_code.

## Control Flow
Filesystem operations create an `ErrorHandler` with optional paths; on errors it either stores an error_code or throws a formatted `filesystem_error` with the right path context.

## Dependencies
Depends on filesystem, system_error, string, cstdarg, Windows errors when applicable, and `format_string.h`. Direct includes observed in the file include `__assert`, `__chrono/time_point.h`, `__config`, `cerrno`, `cstdarg`, `cstddef`, `cstdint`, `filesystem`, `string`, `system_error`. Notable gates/macros include `_LIBCPP_ASSERT_INTERNAL`, `_LIBCPP_ATTRIBUTE_FORMAT`, `_LIBCPP_BEGIN_NAMESPACE_FILESYSTEM`, `_LIBCPP_END_NAMESPACE_FILESYSTEM`, `_LIBCPP_WIN32API`.

## Integration Points
Included by filesystem operation sources to centralize error reporting semantics.

## Risks
Wrong path/error-code pairing changes observable exception messages; throw-vs-error_code behavior must match standard overload contracts.

## Test/Build Signals
Filesystem error handling tests and exception-message tests validate it.
