# Research: sources/llvm-project/compiler-rt/lib/asan/tests/asan_test_config.h

## Purpose
This header centralizes compile-time configuration required by ASan unit-test utilities. It is intended to be included only through `asan_test_utils.h`.

## Important APIs/Data Structures
It requires definitions for `ASAN_UAR`, `ASAN_HAS_EXCEPTIONS`, and `ASAN_HAS_IGNORELIST`. It defines defaults for `ASAN_NEEDS_SEGV`, `ASAN_AVOID_EXPENSIVE_TESTS`, and `ASAN_PCRE_DOTALL`, and imports `std::string`.

## Control Flow
The header has preprocessor control flow only: it rejects direct inclusion, errors when required macros are absent, defaults `ASAN_NEEDS_SEGV` based on `_WIN32`, and disables expensive tests unless explicitly enabled.

## Dependencies
It depends on the CMake file passing the required `-D` macros and on `asan_test_utils.h` setting `INCLUDED_FROM_ASAN_TEST_UTILS_H`.

## Integration Points
`asan_test_utils.h` includes this file unless `SANITIZER_EXTERNAL_TEST_CONFIG` is defined. Test sources then consume the resulting configuration macros.

## Risks
Missing CMake definitions produce compile errors. Direct inclusion is intentionally rejected, so new tests should include `asan_test_utils.h` instead.

## Test/Build Signals
Successful compilation of ASan tests confirms the required macro contract between CMake and headers is intact.
