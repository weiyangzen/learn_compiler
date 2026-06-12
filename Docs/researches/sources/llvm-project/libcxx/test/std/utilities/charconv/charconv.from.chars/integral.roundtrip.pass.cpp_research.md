# Research: sources/llvm-project/libcxx/test/std/utilities/charconv/charconv.from.chars/integral.roundtrip.pass.cpp

## Purpose
This test validates integral `std::from_chars` by round-tripping values generated through the shared charconv test base. It covers representative unsigned and signed values across bases 2 through 36, including limits.

## Important APIs/Data Structures
The file targets the same integral `std::from_chars` overload as the basic test but uses `roundtrip_test_base<T>` from `charconv_test_helpers.h`. It also uses `std::numeric_limits`, `TEST_CONSTEXPR_CXX23`, `integrals`, and `all_signed`.

## Control Flow
`test_basics` exercises zero, positive sample values, octal/decimal/hex examples, and for every base 2 to 36 tests `1`, `-1`, lowest, max, and half max. `test_signed` adds explicitly negative values and signed limits. `main` runs the composite test at runtime and as a C++23 `static_assert`.

## Dependencies
The file includes `<charconv>`, `<system_error>`, `test_macros.h`, and `charconv_test_helpers.h`. It also adds a large constexpr step budget when the feature `has-fconstexpr-steps` is available.

## Integration Points
This file ties `from_chars` to the charconv roundtrip helpers, implicitly validating consistency with the corresponding `to_chars` formatting used by the base.

## Risks
The constexpr test is computationally heavy, hence the explicit step-count flag. Roundtrip testing can miss grammar-specific invalid-input behavior, which is covered by other files.

## Test/Build Signals
The test is disabled before C++17. Passing requires all runtime roundtrips and, in C++23 and newer, the same work to succeed in constant evaluation.
