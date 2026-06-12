# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.monetary/locale.money.get/locale.money.get.members/get_long_double_overlong.pass.cpp

## Purpose
- Ensures `money_get::do_get` handles inputs longer than its internal stack buffer by parsing very long digit sequences for both narrow and wide character types.

## Important APIs/Data Structures
- Template `my_basic_facet<CharT> : std::money_get<CharT, cpp17_input_iterator<const CharT*>>`.
- `MAKE_STRING`, `MAKE_CSTRING`, `cpp17_input_iterator`, `std::ios`, `std::ios_base::iostate`, and `long double` result storage.

## Control Flow
- Defines digit-count/result pairs for 60, 120, 180, 240, and 300 trailing zeroes.
- For each count, parses positive and negative huge integers and verifies `2.0E...L` results with EOF.
- Also parses fractional strings such as `0.` plus many zeroes plus `2`; because the classic monetary parser stops at the decimal point, it verifies early iterator positions and zero results.
- Runs the template for `char` and, when supported, `wchar_t`.

## Dependencies
- Header dependencies visible in the file: `<cassert>`, `<cstddef>`, `<ios>`, `<locale>`, `<streambuf>`, `<string>`, `"make_string.h"`, `"test_macros.h"`, `"test_iterators.h"`.
- Uses `cpp17_input_iterator` and `base()` from `test_iterators.h` to force input-iterator parsing paths and verify final iterator positions.
- Uses `test_macros.h` feature macros and lit substitutions such as wide-character availability and C++ standard level checks.

## Integration Points
- Targets the implementation boundary between `money_get` parsing and temporary buffer allocation/growth.

## Risks
- Exact floating-point exponent results rely on `long double` range and formatting assumptions, though the selected exponents remain within typical extended precision range.

## Test/Build Signals
- No explicit lit `REQUIRES`, `UNSUPPORTED`, `XFAIL`, or additional compile flag annotations are present.
- The executable is assertion-driven: success is normal process exit after all `assert` and `static_assert` checks pass.

