# Research: sources/llvm-project/libcxx/test/support/test_tzdb.h

## Purpose
Declares a libc++-only overridable hook for locating the chrono time-zone database during tests.

## Important APIs/Data Structures
std::chrono::__libcpp_tzdb_directory() declared with libc++ ABI and availability macros when _LIBCPP_VERSION is defined.

## Control Flow
No runtime body is present; tests or the library provide/override the function so tzdb tests can redirect database lookup.

## Dependencies
Depends on <string_view> and libc++ internal namespace/ABI macros made available when compiling against libc++.

## Integration Points
Integrated with chrono tzdb tests that need a test-controlled timezone database path not exposed by public <chrono>.

## Risks
Non-libc++ builds intentionally get an empty header. Signature or visibility drift can break overrides or ABI annotations.

## Test/Build Signals
Build signal is successful declaration under libc++; link/runtime signal appears only in tzdb tests that provide or call the override.
