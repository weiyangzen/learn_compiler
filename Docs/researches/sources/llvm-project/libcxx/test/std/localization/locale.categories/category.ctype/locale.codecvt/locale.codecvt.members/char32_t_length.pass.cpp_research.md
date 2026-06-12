# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.ctype/locale.codecvt/locale.codecvt.members/char32_t_length.pass.cpp

## Purpose
- Checks how many external bytes can be consumed for a requested maximum internal character count.

## Important APIs/Data Structures
- Facet type alias `F = std::codecvt<char32_t, char, std::mbstate_t>`.
- `std::locale::classic()`, `std::use_facet<F>`, `std::mbstate_t`, and `F::result` where conversion members are called.

## Control Flow
- Obtains the classic locale facet and calls `length` repeatedly against a fixed input buffer.
- Asserts zero length for max zero, exact consumption for in-range maxima, and clipping at the input end when max exceeds available input.

## Dependencies
- Header dependencies visible in the file: `<locale>`, `<cassert>`, `"test_macros.h"`.
- Uses `test_macros.h` feature macros and lit substitutions such as wide-character availability and C++ standard level checks.

## Integration Points
- Anchors the libc++ conformance contract for the `std::codecvt<char32_t, char, std::mbstate_t>` specialization used by locale-aware streams and conversion code.
- Complements neighboring codecvt type and virtual tests by checking the public member wrapper behavior.

## Risks
- The UTF-32 tests assume ASCII-compatible ordinary `char` values and mark z/OS EBCDIC targets unsupported where conversions use string literals.

## Test/Build Signals
- Lit annotations: `ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_DISABLE_DEPRECATION_WARNINGS`; `XFAIL: target={{.+}}-zos{{.*}}`.
- The executable is assertion-driven: success is normal process exit after all `assert` and `static_assert` checks pass.

