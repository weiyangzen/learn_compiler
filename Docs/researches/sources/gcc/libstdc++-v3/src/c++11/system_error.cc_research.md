# Research: sources/gcc/libstdc++-v3/src/c++11/system_error.cc

## Purpose
Implements the libstdc++ runtime pieces behind `<system_error>`. The file provides the concrete `std::error_category` singletons for the generic and system domains, the message-generation logic for those categories, and supporting `error_code` / `error_condition` behavior that cannot stay header-only.

## Important APIs/Data Structures
- `strerror_string(int err)`: internal helper that normalizes platform error text into a `std::string`.
- `constant_init<T>`: union-based wrapper used to construct category singletons with constant initialization semantics and without destructor work.
- `generic_error_category` and `system_error_category`: concrete `std::error_category` subclasses overriding `name()`, `message()`, and equivalence/default-condition behavior.
- `generic_category_instance` and `system_category_instance`: `__constinit` singleton storage for the two categories.
- Public exports in `namespace std`: `system_category()`, `generic_category()`, `error_category::~error_category()`, `system_error::~system_error()`, `error_code::default_error_condition()`, and `_M_message()` for the COW-string bridge when `_GLIBCXX_USE_CXX11_ABI` is enabled.

## Control Flow
- On POSIX-like targets with `strerror_r`, `strerror_string` grows a string buffer in a loop and retries until the platform `strerror_r` variant reports success.
- On platforms without `strerror_r`, it falls back to `strerror`, explicitly noting that this path is not thread-safe.
- `generic_error_category::message()` delegates directly to `strerror_string`.
- `system_error_category::message()` either uses Win32 `FormatMessageA` plus `LocalFree`-backed RAII cleanup, or reuses `strerror_string` on non-Windows targets.
- `system_error_category::default_error_condition()` maps native codes into portable `std::errc` space. On Windows it translates many `ERROR_*` values into POSIX `errno` values; on other targets it recognizes the configured errno macro set and routes known values to the generic category, otherwise leaving them in the system category.
- The bottom of the file exposes the singleton accessors and default `error_category` algorithms, with `_M_message()` converting the new-ABI `std::string` result back into the old COW string representation when needed.

## Dependencies
- Standard headers: `<cstring>`, `<system_error>`, `<limits>`, `<errno.h>`.
- Libstdc++ internals: `<bits/functexcept.h>` for throwing helpers and ABI support macros from `<bits/c++config.h>` through `<system_error>`.
- Platform APIs: `strerror_r` / `strerror`, Win32 `FormatMessageA`, `LocalFree`, and a large set of `ERROR_*` constants.

## Integration Points
- Used by all code that constructs or inspects `std::error_code`, `std::error_condition`, `std::system_error`, or category singletons.
- The Windows mapping table is an integration seam between Win32-native failures and the portable `<system_error>` model expected by higher-level library components such as filesystem and threading.
- `_M_message()` exists specifically to bridge the C++11 string ABI and the older copy-on-write string ABI inside libstdc++.

## Risks
- The non-`strerror_r` fallback uses `strerror`, so thread-safety depends on platform behavior.
- The Windows translation table is maintenance-heavy; missing or incorrect mappings change observable `default_error_condition()` results.
- The file relies on subtle constant-initialization and ABI-bridging mechanics, so small refactors can create startup-order or binary-compatibility regressions.

## Test/Build Signals
- Built as part of the libstdc++ runtime, not as an optional feature source.
- Compile-time branching is heavy: `_WIN32`, `__CYGWIN__`, `_GLIBCXX_HAVE_STRERROR_R`, `_GLIBCXX_USE_CXX11_ABI`, `__AVR__`, and the configured errno macro set all alter behavior.
- Any tests covering `std::generic_category()`, `std::system_category()`, `error_code::message()`, or platform-specific default-condition mappings exercise this file indirectly.
