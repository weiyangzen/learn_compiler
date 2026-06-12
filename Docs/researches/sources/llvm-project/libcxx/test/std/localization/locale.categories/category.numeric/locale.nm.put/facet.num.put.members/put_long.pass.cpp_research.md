# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.numeric/locale.nm.put/facet.num.put.members/put_long.pass.cpp

## Purpose

This libc++ conformance test validates `std::num_put<char, OutputIterator>::put(iter_type, ios_base&, char_type, long) const` for `long` values. It checks decimal, octal, and hexadecimal rendering, locale-driven digit grouping, base prefixes, signs, uppercase conversion, field width, fill characters, and post-formatting width reset behavior.

## Important APIs/Data Structures

- `F` aliases `std::num_put<char, cpp17_output_iterator<char*> >`, so every assertion exercises `num_put` through the C++17 output-iterator test adapter rather than through an ostream.
- `my_facet` publicly derives from `F` and exposes a constructor forwarding the `refs` count to the base facet. The test constructs `const my_facet f(1)` to avoid locale ownership deleting the stack facet.
- `my_numpunct` derives from `std::numpunct<char>` and overrides `do_thousands_sep()` to return `_` plus `do_grouping()` to return `"\1\2\3"`. This creates visible non-uniform grouping such as `1_00_0`, `123_46_7`, and `7f_fff_ff_f`.
- Each case writes into a fixed `char str[50]`, captures the returned iterator from `f.put(...)`, and builds `std::string ex(str, base(iter))`. The `base(iter)` helper comes from `test_iterators.h`.
- The formatting state is controlled with standard manipulators on a standalone `std::ios ios(0)`: `std::oct`, `std::hex`, `std::showbase`, `std::showpos`, `std::uppercase`, `std::left`, `std::right`, and `std::internal`.

## Control Flow

`main` constructs one facet and runs a sequence of isolated scoped cases. The first group covers default decimal output for `0`, positive, and negative `long` values, including `showpos` for positive numbers and zero. The octal group checks conversion of `1000` to `1750`, optional `0` prefix under `showbase`, and the special cases where neither `showbase` nor `showpos` adds extra text for zero in non-decimal bases.

The hexadecimal group checks lowercase digits, `0x` prefix, uppercase `0X`/digits, and locale grouping when a custom `numpunct` facet is imbued. Later cases focus on grouped octal and hex values with width `15`, fill `'*'`, and left/right/internal adjustment. The final decimal locale cases check positive and negative signs with grouping and width `10`, including internal padding after the sign.

Most scoped tests construct a fresh `std::ios` object, set only the flags needed for that assertion, call `f.put`, and compare the exact string. The cases that use width also assert `ios.width() == 0` after formatting where that behavior is part of the expected `num_put` contract.

## Dependencies

- Standard library headers: `<locale>`, `<ios>`, `<cassert>`, and `<streambuf>`.
- libc++ test support headers: `"test_macros.h"` and `"test_iterators.h"`.
- The test depends on `std::locale::classic()` and a dynamically allocated `my_numpunct` facet for custom grouping.
- It relies on `cpp17_output_iterator<char*>` and `base(iter)` from the libc++ test iterator utilities to verify the exact emitted range.

## Integration Points

This file belongs to the libc++ localization numeric category tests for `locale.nm.put/facet.num.put.members`. It directly exercises the `long` overload of `num_put::put`, so failures point at integer formatting behavior in the locale output facet implementation, especially code shared with other integral overloads.

The custom `numpunct` facet integrates through `ios.imbue(std::locale(std::locale::classic(), new my_numpunct))`, confirming that `num_put` consults the active locale for thousands separators and grouping while preserving base prefixes and sign placement. The iterator adapter integration ensures the facet works with generic output iterators, not only stream buffers.

## Risks

- Exact grouping placement is sensitive to the standard's grouping rules and to where prefixes/signs are excluded from grouping. A change that groups `0x`/`0X` or sign characters as digits would break several assertions.
- Internal alignment differs by prefix/sign: octal internal alignment behaves like right alignment for positive prefixed octal, while hexadecimal internal padding is expected after `0x`. These cases are easy to regress when refactoring padding logic.
- The buffer is fixed-size but the expected outputs are short; future expansion must keep emitted strings within `char str[50]`.
- The test uses a narrow `long` value `2147483647`; on common platforms this is portable, but it does not probe platform-specific `LONG_MAX` width differences.

## Test/Build Signals

- Successful execution returns `0` after all `assert` checks pass.
- Assertion failures identify mismatches in exact formatted strings or failure to reset `ios.width()` to zero.
- The file has no unsupported or expected-failure annotations, so it is intended to run as a normal libc++ `.pass.cpp` test.
- Useful signals from this test are regressions in integer base conversion, locale grouping, base prefix casing, sign emission, fill/alignment behavior, and the `cpp17_output_iterator` path through `num_put`.
