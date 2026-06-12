# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.ctype/locale.ctype.byname/scan_not.pass.cpp

## Purpose
- Verifies `scan_not` returns the first wide character not matching each mask in named and C locales.

## Important APIs/Data Structures
- `std::locale`, `std::ctype_byname<char>`, `std::ctype_byname<wchar_t>`, `std::ctype<char>`, or `std::ctype<wchar_t>` depending on the member under test.
- `std::use_facet`, `std::has_facet`, `ctype_base::mask` constants, and member functions such as `is`, `scan_is`, `scan_not`, `narrow`, `widen`, `tolower`, and `toupper`.

## Control Flow
- Builds the sample wide string containing accented, space, alphabetic, control, punctuation, lower, and digit characters.
- Calls `scan_not` for every important mask and checks the returned pointer offset for both `en_US.UTF-8` and `C` locale behavior.
- Includes Windows-specific expectations for Unicode classification in the `C` locale.

## Dependencies
- Header dependencies visible in the file: `<locale>`, `<string>`, `<vector>`, `<cassert>`, `<stdio.h>`, `"test_macros.h"`, `"platform_support.h"`.
- Uses libc++ test locale-name macros from `platform_support.h` rather than spelling host-specific locale names inline.
- Uses `test_macros.h` feature macros and lit substitutions such as wide-character availability and C++ standard level checks.

## Integration Points
- Connects libc++ locale facets to host C library locale data through named locale macros from the test support layer.
- These files exercise behavior that ordinary `std::locale::classic()` ctype tests cannot cover, especially accented wide-character classification and conversion.

## Risks
- Named-locale tests are sensitive to host locale installation and C library behavior, so lit `REQUIRES` and `XFAIL` annotations are part of the contract.
- Windows-specific branches mean a single expected table cannot be applied blindly across platforms.
- Android/Bionic locale support is explicitly marked incomplete for this behavior.

## Test/Build Signals
- Lit annotations: `REQUIRES: locale.en_US.UTF-8`; `XFAIL: no-wide-characters`; `XFAIL: LIBCXX-ANDROID-FIXME`.
- The executable is assertion-driven: success is normal process exit after all `assert` and `static_assert` checks pass.

