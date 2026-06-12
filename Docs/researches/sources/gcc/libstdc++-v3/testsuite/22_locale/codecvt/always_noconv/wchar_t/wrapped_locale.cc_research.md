# Research: sources/gcc/libstdc++-v3/testsuite/22_locale/codecvt/always_noconv/wchar_t/wrapped_locale.cc

## Purpose
This compile-focused codecvt facet test checks whether `always_noconv()` matches the locale and character-type combination exercised by the file. It distinguishes true no-conversion paths from locales that require multibyte translation.

## Important APIs/Data Structures
Important APIs are std::codecvt, always_noconv, std::locale, std::use_facet. Key data structures are std::locale, std::codecvt facet, __gnu_test callback wrapper. Local test entry points and scaffolding are main.

## Control Flow
The wrapper renames the included baseline `main`, imports the baseline test body from `1.cc`, registers the baseline function in a callback container, and reruns it under altered environment or locale setup.

## Dependencies
Direct dependencies are <testsuite_hooks.h>, "1.cc". Locale-sensitive wrapper variants also depend on the testsuite callback helpers that rerun a baseline test under modified locale setup.

## Integration Points
These files integrate named-locale availability, global or wrapped locale setup, and `std::codecvt` facet dispatch. The wrapper variants also verify the testsuite’s locale rerun helpers.

## Risks
Locale and Unicode conversion code is sensitive to platform locale data, state handling, endianness, surrogate processing, and `char8_t` configuration. These files cover representative happy paths, not every malformed-input case.

## Test/Build Signals
The primary signal is a clean `compile` result under the targeted language mode. Compile-only files pass by producing the expected declarations, macro values, or valid template instantiations without extra diagnostics.
