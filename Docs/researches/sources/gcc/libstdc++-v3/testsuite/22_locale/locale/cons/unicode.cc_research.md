# Research: sources/gcc/libstdc++-v3/testsuite/22_locale/locale/cons/unicode.cc

## Purpose
This file is part of the libstdc++ locale testsuite. It targets `locale/cons/unicode.cc` and uses the DejaGnu harness plus local assertions to validate a narrow piece of locale functionality.
Context note: source comment identifies the target as `22.1.1.2 locale constructors and destructors [lib.locale.cons]`.

## Important APIs/Data Structures
- APIs: std::locale::classic(); std::use_facet<Facet>(locale); std::has_facet<Facet>(locale); std::locale::id facet registration token; VERIFY(...) test assertions from testsuite_hooks.h.
- Data structures / local types: class `gnu_facet` derived from `std::locale::facet`; typedef `c_codecvt` = `std::codecvt<char, char, std::mbstate_t>`; typedef `w_codecvt` = `std::codecvt<wchar_t, char, std::mbstate_t>`; typedef `u16_codecvt` = `std::codecvt<char16_t, char, std::mbstate_t>`; typedef `u32_codecvt` = `std::codecvt<char32_t, char, std::mbstate_t>`; typedef `u16u8_codecvt` = `std::codecvt<char16_t, char8_t, std::mbstate_t>`.

## Control Flow
The translation unit defines `test01` and `main` executes them in sequence. Inside those helpers, the code constructs locales or facets, performs a focused series of `VERIFY` assertions, and exits on the first logical regression signaled by the testsuite harness.

## Dependencies
- Headers: `cwchar`, `locale`, `stdexcept`, `typeinfo`, `testsuite_hooks.h`, `ext/codecvt_specializations.h`
- Iconv prerequisites: ISO-8859-1.
- Depends on libstdc++ testsuite support from `testsuite_hooks.h` for `VERIFY` and, in wrapper files, callback helpers such as `func_callback` and `run_tests_wrapped_*`.
- Uses GNU extension codecvt specializations from `ext/codecvt_specializations.h`.

## Integration Points
- Integrates with the libstdc++ DejaGnu testsuite as a focused regression or conformance probe for one locale subfeature.

## Risks
- Encoding sensitivity: regressions can depend on charset conversion support, endianness expectations, or platform codecvt behavior.

## Test/Build Signals
- dg directives: // { dg-do run { target c++11 } }; // { dg-require-iconv "ISO-8859-1" }
