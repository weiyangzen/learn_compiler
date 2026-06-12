# Research: sources/gcc/libstdc++-v3/testsuite/22_locale/codecvt/codecvt_unicode_char8_t.cc

## Purpose
This file is part of the libstdc++ locale testsuite. It targets `codecvt/codecvt_unicode_char8_t.cc` and uses the DejaGnu harness plus local assertions to validate a narrow piece of locale functionality.

## Important APIs/Data Structures
- APIs: std::locale::classic(); std::use_facet<Facet>(locale); std::has_facet<Facet>(locale).
- Data structures / local types: alias `codecvt_c32_c8` = `codecvt<char32_t, char8_t, mbstate_t>`; alias `codecvt_c16_c8` = `codecvt<char16_t, char8_t, mbstate_t>`.

## Control Flow
The translation unit defines `test_utf8_utf32_codecvts`, `test_utf8_utf16_codecvts` and `main` executes them in sequence. Inside those helpers, the code constructs locales or facets, performs a focused series of `VERIFY` assertions, and exits on the first logical regression signaled by the testsuite harness.

## Dependencies
- Headers: `codecvt_unicode.h`

## Integration Points
- Integrates with the libstdc++ DejaGnu testsuite as a focused regression or conformance probe for one locale subfeature.

## Risks
- Encoding sensitivity: regressions can depend on charset conversion support, endianness expectations, or platform codecvt behavior.

## Test/Build Signals
- dg directives: // { dg-do run { target c++11 } }; // { dg-require-cstdint "" }; // { dg-options "-fchar8_t" }
