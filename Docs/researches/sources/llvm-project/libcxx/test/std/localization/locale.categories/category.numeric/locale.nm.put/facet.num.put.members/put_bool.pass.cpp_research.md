# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.numeric/locale.nm.put/facet.num.put.members/put_bool.pass.cpp

## Purpose

This file verifies `std::num_put<char, OutputIterator>::put` for boolean output.

## Important APIs/Data Structures

The main API is `num_put::put(iter_type, ios_base&, char_type fill, bool)`. The test uses `cpp17_output_iterator<char*>`, stream `boolalpha`, and a custom `my_numpunct` facet overriding `do_truename()` and `do_falsename()` to return `yes` and `no`.

## Control Flow

`main` formats `false` and `true` three ways: default numeric boolean output (`0` and `1`), classic boolalpha names (`false` and `true`), and boolalpha with an imbued custom `numpunct` facet (`no` and `yes`). Each output is collected from the raw buffer using `base(iter)` and compared exactly.
## Dependencies

The test depends on `<locale>`, `<ios>`, `<cassert>`, `<streambuf>`, `test_macros.h`, and `test_iterators.h`. Direct includes are <locale>, <ios>, <cassert>, <streambuf>, "test_macros.h", "test_iterators.h". Lit/build annotations: No explicit lit feature or XFAIL annotations.

## Integration Points

This connects numeric output formatting to stream flags and the `numpunct` locale facet, ensuring `num_put` consults the currently imbued locale for boolalpha names.

## Risks

A regression could ignore `boolalpha`, bypass custom `numpunct`, or write the wrong amount through a C++17 output iterator.

## Test/Build Signals

A passing run produces exact strings `0`, `1`, `false`, `true`, `no`, and `yes` with no special locale feature requirements.
