# Research: sources/llvm-project/libcxx/src/system_error.cpp

## Purpose
Implements libc++ error categories, message formatting, `error_code`, `error_condition`, `system_error`, and system-error throwing support.

## Important APIs/Data Structures
Key types are hidden `__generic_error_category`, `__system_error_category`, and `__do_message`. Public definitions include `generic_category`, `system_category`, message methods, `system_error` constructors, and `__throw_system_error`.

## Control Flow
Message generation uses thread-safe `strerror_r` variants or `strerror_s`, preserving `errno`; Windows uses `FormatMessageA`. Category singletons are `constinit` unions with suppressed destruction. Default conditions map system errors to generic errors when appropriate.

## Dependencies
Uses system-error headers, strings, optional, C errno/string APIs, libc++ verbose abort, `config_elast.h`, and Windows headers when enabled.

## Integration Points
Central error-reporting implementation used by threading, filesystem, locale, and other libc++ components.

## Risks
`strerror_r` ABI differences, `errno` preservation, `_LIBCPP_ELAST` bounds, Windows error mapping completeness, and singleton lifetime/ABI are critical.

## Test/Build Signals
Signals include category/message tests, Windows mapping tests, no-exceptions abort behavior, no-thread builds, and errno preservation checks.
