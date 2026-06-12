# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/syncstream.version.compile.pass.cpp

## Purpose
This generated compile-pass test validates the feature-test macro exposed by `<syncstream>`. It checks synchronized buffered output support in localization-enabled configurations.

## Important APIs and data structures
The single macro under test is `__cpp_lib_syncbuf`, expected to have value `201803L` in C++20 and later. It represents `std::syncbuf` and synchronized output stream support.

## Control flow
The file includes `<syncstream>` and `test_macros.h`, then branches on `TEST_STD_VER`. Modes before C++20 reject `__cpp_lib_syncbuf`; C++20, C++23, and C++26-or-later require the macro and validate `201803L`, with libc++ implementation gates where applicable.

## Dependencies
The source is marked `// UNSUPPORTED: no-localization`. It depends on `<syncstream>`, `test_macros.h`, generated support-limits metadata, and `_LIBCPP_VERSION` conditionals.

## Integration points
This test ties synchronized iostream feature detection to libc++ localization/iostream support and `<version>`. It is adjacent to other iostream support-limits tests such as `<ostream>`, `<istream>`, and `<sstream>`.

## Risks
The feature depends on the iostream stack, so no-localization configurations must be skipped. Advertising `__cpp_lib_syncbuf` before implementation support is complete would falsely enable synchronized stream code.

## Test/build signals
Lit skips the source for `no-localization`; otherwise successful compilation confirms the expected macro state and value for the active dialect.
