# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.ctype/locale.codecvt.byname/codecvt_byname_char16_t_char.depr_in_cxx20.verify.cpp

## Purpose
This diagnostic verification test covers `std::codecvt_byname` facet construction and deprecation coverage. The in-file synopsis focuses on: <locale>; codecvt_byname<char16_t, char, mbstate_t>; Don't test for the exact type since the underlying type of.

## Important APIs/Data Structures
Includes `<locale>`, `"../with_public_dtor.hpp"`. Important local declarations include `void f() `. The key APIs are `std::codecvt`, `std::codecvt_byname`, `std::mbstate_t`, facet typedefs such as `intern_type`/`extern_type`, and conversion members like `in`, `out`, `length`, `encoding`, `max_length`, `always_noconv`, and `unshift` when present.

## Control Flow
The control flow expects annotated compiler diagnostics rather than successful execution. There is no persistent state beyond local objects and standard facet state variables created for the individual checks.

## Dependencies
Depends on standard headers `<locale>`; local libc++ test support headers `"../with_public_dtor.hpp"`; lit directives `UNSUPPORTED: c++03, c++11, c++14, c++17`.

## Integration Points
Integrates with libc++ locale facet implementations and the test harness locale feature matrix; it verifies both direct facet construction and use through `std::locale` where the file creates or queries facets.

## Risks
Lit directives are part of the expected behavior; changing them can alter platform coverage; locale availability, native execution, character set, and platform c library behavior can affect results; the test is sensitive to diagnostic wording, overload resolution, and compiler extension behavior; standard-version gates and deprecation warnings must stay aligned with libc++ policy.

## Test/Build Signals
Expected as a diagnostic verification test in the libc++ lit suite. A successful signal is that the verifier observes the expected diagnostics. Relevant in-file directives: `UNSUPPORTED: c++03, c++11, c++14, c++17`.
