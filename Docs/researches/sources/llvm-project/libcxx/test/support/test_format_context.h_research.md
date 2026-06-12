# Research: sources/llvm-project/libcxx/test/support/test_format_context.h

## Purpose
Provides vendor-specific helpers to construct `std::basic_format_context`, whose construction is not specified as a public portable operation.

## Important APIs/Data Structures
Defines `test_format_context_create(out_it, args)` and, when localization is enabled, `test_format_context_create(out_it, args, std::locale)`.

## Control Flow
Under libc++, the helpers forward to `std::__format_context_create`, moving the output iterator and optional locale.

## Dependencies
Requires C++20 or later, `test_macros.h`, `<format>`, and optionally `<locale>`. Non-libc++ configurations trigger a compile-time error.

## Integration Points
Format tests use this to instantiate contexts for formatter and argument tests without depending on unspecified constructors.

## Risks
Tied to libc++ private API under `_LIBCPP_VERSION`; library-internal changes must be reflected here.

## Test/Build Signals
Compilation in libc++ C++20+ verifies the private creation hook. Non-libc++ vendors must provide their own implementation.
