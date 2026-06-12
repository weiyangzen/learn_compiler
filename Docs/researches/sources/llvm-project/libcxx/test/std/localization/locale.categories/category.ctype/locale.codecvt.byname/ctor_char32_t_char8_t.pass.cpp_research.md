# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.ctype/locale.codecvt.byname/ctor_char32_t_char8_t.pass.cpp

## Purpose
This runtime conformance test covers `std::codecvt_byname` facet construction and deprecation coverage. The in-file synopsis focuses on: <locale>; template <> class codecvt_byname<char32_t, char8_t, mbstate_t>; explicit codecvt_byname(const char* nm, size_t refs = 0);.

## Important APIs/Data Structures
Includes `<locale>`, `<cassert>`, `"test_macros.h"`. Important local declarations include `typedef std::codecvt_byname<char32_t, char8_t, std::mbstate_t> F;`; `class my_facet`; `int main(int, char**)`; `std::locale l(std::locale::classic(), new my_facet("en_US"));`; `std::locale l(std::locale::classic(), &f);`; `std::locale l(std::locale::classic(), new my_facet(std::string("en_US")));`. The key APIs are `std::codecvt`, `std::codecvt_byname`, `std::mbstate_t`, facet typedefs such as `intern_type`/`extern_type`, and conversion members like `in`, `out`, `length`, `encoding`, `max_length`, `always_noconv`, and `unshift` when present.

## Control Flow
The control flow enters `main` and runs a linear sequence of conformance checks, uses helper test functions or overload probes to keep individual cases isolated, uses 12 runtime `assert` checks. There is no persistent state beyond local objects and standard facet state variables created for the individual checks.

## Dependencies
Depends on standard headers `<locale>`, `<cassert>`; local libc++ test support headers `"test_macros.h"`; lit directives `UNSUPPORTED: c++03, c++11, c++14, c++17`; `XFAIL: availability-char8_t_support-missing`.

## Integration Points
Integrates with libc++ locale facet implementations and the test harness locale feature matrix; it verifies both direct facet construction and use through `std::locale` where the file creates or queries facets.

## Risks
Lit directives are part of the expected behavior; changing them can alter platform coverage; locale availability, native execution, character set, and platform c library behavior can affect results; standard-version gates and deprecation warnings must stay aligned with libc++ policy.

## Test/Build Signals
Expected as a runtime conformance test in the libc++ lit suite. A successful signal is compilation plus clean execution with all `assert` checks passing. Relevant in-file directives: `UNSUPPORTED: c++03, c++11, c++14, c++17`; `XFAIL: availability-char8_t_support-missing`.
