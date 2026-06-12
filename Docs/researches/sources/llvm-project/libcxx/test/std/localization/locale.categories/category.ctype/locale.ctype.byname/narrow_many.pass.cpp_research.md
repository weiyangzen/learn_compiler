# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.ctype/locale.ctype.byname/narrow_many.pass.cpp

## Purpose
- Verifies range wide-to-narrow conversion in ISO-8859-1 and UTF-8 named locales.

## Important APIs/Data Structures
- `std::locale`, `std::ctype_byname<char>`, `std::ctype_byname<wchar_t>`, `std::ctype<char>`, or `std::ctype<wchar_t>` depending on the member under test.
- `std::use_facet`, `std::has_facet`, `ctype_base::mask` constants, and member functions such as `is`, `scan_is`, `scan_not`, `narrow`, `widen`, `tolower`, and `toupper`.

## Control Flow
- Runs one `fr_CA.ISO8859-1` case where `U+00DA` can narrow to byte `0xDA` and one `en_US.UTF-8` case where that character falls back to the supplied default `*`.
- The range variant verifies each output byte and that the returned source pointer reaches the end.

## Dependencies
- Header dependencies visible in the file: `<locale>`, `<string>`, `<vector>`, `<cassert>`, `"test_macros.h"`, `"platform_support.h"`.
- Uses libc++ test locale-name macros from `platform_support.h` rather than spelling host-specific locale names inline.
- Uses `test_macros.h` feature macros and lit substitutions such as wide-character availability and C++ standard level checks.

## Integration Points
- Connects libc++ locale facets to host C library locale data through named locale macros from the test support layer.
- These files exercise behavior that ordinary `std::locale::classic()` ctype tests cannot cover, especially accented wide-character classification and conversion.

## Risks
- Named-locale tests are sensitive to host locale installation and C library behavior, so lit `REQUIRES` and `XFAIL` annotations are part of the contract.

## Test/Build Signals
- Lit annotations: `REQUIRES: locale.en_US.UTF-8`; `REQUIRES: locale.fr_CA.ISO8859-1`; `XFAIL: no-wide-characters`.
- The executable is assertion-driven: success is normal process exit after all `assert` and `static_assert` checks pass.

