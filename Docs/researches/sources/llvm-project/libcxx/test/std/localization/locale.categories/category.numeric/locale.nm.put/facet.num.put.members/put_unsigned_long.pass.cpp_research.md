# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.numeric/locale.nm.put/facet.num.put.members/put_unsigned_long.pass.cpp

## Purpose
Exercises `std::num_put` formatted output for unsigned long, with exact checks for emitted text, format flags, locale grouping, fill, width, and iterator advancement.

## Important APIs/data structures
Synopsis under test: `class num_put<charT, OutputIterator> iter_type put(iter_type s, ios_base& iob, char_type fill, unsigned long v) const;`. Important local declarations: `typedef std::num_put<char, cpp17_output_iterator<char*> > F;`. Custom/helper structures: `my_facet`, `my_numpunct`, `p1`.

## Control flow
`main` creates a derived facet, formats fixed values into a character buffer through a test output iterator, derives the emitted string from `base(iter)`, and asserts exact text and stream state. Representative checks: `ex == "0")`; `ex == "1")`; `ex == (sizeof(unsigned long) == 4 ? "4294967295" : "18446744073709551615"))`; `ex == (sizeof(unsigned long) == 4 ? "4294966296" : "18446744073709550616"))`; `ex == "1000")`; `ex == "1750")`; `ex == "01750")`

## Dependencies
Direct includes/dependencies visible in this listed source file: <locale>, <ios>, <cassert>, <streambuf>, "test_macros.h", "test_iterators.h".

## Integration points
Part of the libc++ numeric output locale conformance matrix; it connects `num_put` public members, virtual facet implementation, `numpunct`, iostream format flags, and iterator-adaptor tests.

## Risks
High-risk areas are exact sign/prefix placement, grouping after base conversion, `showbase` zero handling, `showpos` interaction, `internal` padding, and width reset after output.

## Test/build signals
This is a libc++ `.pass.cpp` test: successful build and execution with all `assert` checks passing is the signal.
