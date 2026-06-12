# Research: sources/llvm-project/libcxx/test/support/test_chrono_leap_second.h

## Purpose
Provides a vendor-specific way to construct `std::chrono::leap_second` for public API tests.

## Important APIs/Data Structures
The public helper is `test_leap_second_create(const std::chrono::sys_seconds&, const std::chrono::seconds&)`.

## Control Flow
For libc++, the helper constructs `std::chrono::leap_second` using `std::__private_constructor_tag`. Other standard library vendors hit a compile-time error requesting a vendor-specific implementation.

## Dependencies
Requires C++20 or later, `test_macros.h`, `<chrono>`, and for libc++ `<__utility/private_constructor_tag.h>`.

## Integration Points
Chrono tests use this to create leap-second values without relying on unspecified public constructors.

## Risks
Tied to libc++ internals under `_LIBCPP_VERSION`; changes to private chrono construction require updating this helper.

## Test/Build Signals
Compilation under libc++ C++20+ confirms the private construction path. Non-libc++ builds deliberately fail until adapted.
