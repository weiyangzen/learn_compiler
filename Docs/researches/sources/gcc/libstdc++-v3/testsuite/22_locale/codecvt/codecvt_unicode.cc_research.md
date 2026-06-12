# Research: sources/gcc/libstdc++-v3/testsuite/22_locale/codecvt/codecvt_unicode.cc

## Purpose
This run-focused Unicode conversion test validates libstdc++ codecvt specializations in c++11. It checks facet registration, reported conversion properties, and concrete UTF input/output behavior for the exercised code-unit types.

## Important APIs/Data Structures
Important APIs are std::has_facet, std::use_facet, codecvt_utf8, codecvt_utf8_utf16, codecvt_utf16. Key data structures are std::locale, std::codecvt facet, mbstate_t, Unicode sample buffers. Local test entry points and scaffolding are test_utf8_utf32_codecvts, test_utf8_utf16_codecvts, test_utf8_ucs2_codecvts, test_utf16_utf32_codecvts, test_utf16_ucs2_codecvts, main.

## Control Flow
The file acts as a dispatcher through test_utf8_utf32_codecvts, test_utf8_utf16_codecvts, test_utf8_ucs2_codecvts, test_utf16_utf32_codecvts, test_utf16_ucs2_codecvts, main. Each helper selects a locale facet or standalone codecvt adapter and forwards it into shared validation routines from `codecvt_unicode.h`.

## Dependencies
Direct dependencies are "codecvt_unicode.h", <codecvt>. `codecvt_unicode.h` contributes the shared Unicode sample data and helper routines used by the dispatcher.

## Integration Points
These files connect the classic-locale facet registry with the standalone Unicode codecvt adapters, so they validate both public facet lookup and concrete encoding behavior.

## Risks
Locale and Unicode conversion code is sensitive to platform locale data, state handling, endianness, surrogate processing, and `char8_t` configuration. These files cover representative happy paths, not every malformed-input case.

## Test/Build Signals
The primary signal is a clean `run` result under c++11: `main` must complete with all `VERIFY` checks satisfied and no unexpected exception or debug failure outside the behavior being targeted.
