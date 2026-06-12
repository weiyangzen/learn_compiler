# Research: sources/llvm-project/libcxx/test/libcxx/depr/depr.strstream/nodiscard.verify.cpp

## Purpose
Verifies nodiscard diagnostics for deprecated `<strstream>` APIs where ignored return values should still warn.

## Important APIs/Data Structures
Important APIs/data structures include `std::istrstream`, `std::ostrstream`, `std::strstream`, `std::strstreambuf`. Expected diagnostics, when present, are part of the public libc++ compatibility contract tested here.

## Control Flow
Control flow is compile-time diagnostic driven: the file intentionally names deprecated or disabled APIs and relies on `expected-warning`/`expected-error` comments to match clang output.

## Dependencies
Depends on `<strstream>` and libc++ test macros when dialect gates or warning controls are needed.

## Integration Points
These files integrate with libc++ deprecation and ABI-compatibility coverage. They protect both the presence of compatibility shims and the diagnostics users see as standards modes advance.

## Risks
The tests are sensitive to dialect flags, `_LIBCPP_ENABLE_CXX17_REMOVED_*` feature toggles, warning category wording, and whether a name is absent, deprecated, or intentionally resurrected by libc++ compatibility macros.

## Test/Build Signals
This is a clang verify-style negative test; expected diagnostics in comments are the success condition. Lit directives present: UNSUPPORTED: no-localization; ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_DISABLE_DEPRECATION_WARNINGS; ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_ENABLE_CXX26_REMOVED_STRSTREAM.
