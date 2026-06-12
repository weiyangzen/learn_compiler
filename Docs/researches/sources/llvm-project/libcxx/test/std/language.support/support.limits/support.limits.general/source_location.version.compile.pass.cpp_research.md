# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/source_location.version.compile.pass.cpp

## Purpose
This generated test verifies the feature-test macro exposed by `<source_location>`. It checks C++20 source location support.

## Important APIs and data structures
The only macro under test is `__cpp_lib_source_location`, expected to have value `201907L` in C++20 and later. It represents `std::source_location` availability.

## Control flow
The source includes `<source_location>` and `test_macros.h`, then branches on `TEST_STD_VER`. Branches before C++20 reject the macro. C++20, C++23, and C++26-or-later require `__cpp_lib_source_location == 201907L`.

## Dependencies
Dependencies are `<source_location>`, `test_macros.h`, and generated support-limits metadata. There are no unsupported lit annotations or implementation-specific gates.

## Integration points
This file plugs source location support into libc++'s generated support-limits matrix and should agree with `<version>` macro reporting.

## Risks
`std::source_location` depends on compiler support, so the macro must only be exposed when both compiler and library support are available. In this file, no explicit guard is present, so the tested configuration assumes normal support.

## Test/build signals
Passing compilation confirms absence before C++20 and presence with value `201907L` from C++20 onward. Any mismatch triggers `#error`.
