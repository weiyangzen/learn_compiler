# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/ios.version.compile.pass.cpp

## Purpose
This generated support-limits test validates the feature-test macro exposed by `<ios>`, specifically the C++23 no-replace file open mode feature.

## Important APIs and data structures
The file tests `__cpp_lib_ios_noreplace`. This macro advertises the `std::ios_base::noreplace` open mode. The expected value is `202207L` in C++23 and later, and the macro must be absent in older dialect modes.

## Control flow
After including `<ios>` and `test_macros.h`, the test uses `TEST_STD_VER` preprocessor branches for every supported dialect bucket from pre-C++14 through post-C++23. Branches before C++23 reject the macro with `#ifdef`; C++23 and C++26-or-later branches require it and validate the exact `202207L` value.

## Dependencies
The source depends on `<ios>` and `test_macros.h`. It is marked `// UNSUPPORTED: no-localization`, reflecting that this iostream header participates in localization-enabled libc++ configurations.

## Integration points
The test participates in the support-limits matrix that cross-checks header-provided macros against the standard feature list. It must remain consistent with `<ios>`, `<version>`, and the libc++ generator metadata.

## Risks
Incorrectly defining `__cpp_lib_ios_noreplace` before C++23 would expose a newer API contract to old dialects. Missing the macro in C++23 or later would prevent portable code from detecting `noreplace` support.

## Test/build signals
The file passes when it compiles cleanly in a localization-enabled test configuration. Any missing, extra, or wrong-valued macro causes a compile-time `#error`.
