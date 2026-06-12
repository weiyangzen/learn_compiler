# Research: sources/llvm-project/libcxx/test/support/asan_testing.h

## Purpose
Provides helper functions for verifying libc++ container AddressSanitizer annotations in tests, with no-op fallbacks when ASan is unavailable.

## Important APIs/Data Structures
Defines `is_contiguous_container_asan_correct` for `std::vector`, `is_double_ended_contiguous_container_asan_correct` for `std::deque`, `is_string_short`, and `is_string_asan_correct` for `std::basic_string`. Uses sanitizer C hooks when ASan features are present.

## Control Flow
Helpers return true during constant evaluation and for unsupported allocator/configuration cases. Under ASan, they call sanitizer verification functions or libc++ internal verification hooks.

## Dependencies
Depends on `test_macros.h`, `<vector>`, `<string>`, `<memory>`, `<type_traits>`, and conditionally `<deque>`.

## Integration Points
Used by container tests to assert annotation correctness without making non-ASan builds fail.

## Risks
This header reaches into libc++ internals such as `__verify_asan_annotations` and `std::__asan_annotate_container_with_allocator`; it is implementation-specific. String SSO detection relies on object layout heuristics.

## Test/Build Signals
Header-only support. In non-ASan builds all helpers return true; in ASan-enabled libc++ builds they expose annotation failures.
