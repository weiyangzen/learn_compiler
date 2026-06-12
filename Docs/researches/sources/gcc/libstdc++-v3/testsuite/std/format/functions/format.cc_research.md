# Research: sources/gcc/libstdc++-v3/testsuite/std/format/functions/format.cc

## Purpose
Provides the main end-to-end runtime suite for `std::format`, covering feature-test macros, parsing errors, standard examples, locale formatting, width handling, character formatting, pointer formatting, defect-report regressions, and Unicode width behavior.

## Important APIs/Data Structures
Important APIs include `std::format`, `std::vformat`, `std::make_format_args`, locale facets such as `std::numpunct`, `std::format_error`, and feature macros `__cpp_lib_format` and `__cpp_lib_format_uchar` checked through both `<format>` and `<version>`.

## Control Flow
The file is organized as many focused helpers: `test_no_args`, `test_unescaped`, `test_std_examples`, `test_alternate_forms`, `test_infnan`, `test_locale`, `test_width`, `test_char`, `test_wchar`, `test_minmax`, `test_p1652r1`, `test_pointer`, `test_bool`, and `test_unicode`; `main` runs them in sequence after the compile-time macro checks at the top.

## Dependencies
It depends on `<format>`, `<version>`, `<string>`, `<limits>`, `<cstdint>`, `<cstdio>`, `testsuite_hooks.h`, locale support, and several feature/target macros such as `UNICODE` and `__SIZEOF_INT128__`.

## Integration Points
This is the broadest `std::format` behavioral integration test in the listed set and effectively acts as a hub validating many lower-level formatter and argument-path assumptions.

## Risks
The file mutates the global locale in places and contains multiple feature-gated branches, so failures can be configuration-sensitive; Unicode width expectations are also encoding- and target-dependent.

## Test/Build Signals
The test is a `dg-do run { target c++20 }` case with additional execution-charset options; success requires the feature-test macro checks, all helper `VERIFY` calls, and all inline exception-path assertions to hold.
