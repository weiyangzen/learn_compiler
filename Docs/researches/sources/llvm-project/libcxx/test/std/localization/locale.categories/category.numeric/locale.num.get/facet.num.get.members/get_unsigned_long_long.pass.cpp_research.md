# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.numeric/locale.num.get/facet.num.get.members/get_unsigned_long_long.pass.cpp

## Purpose
Exercises `std::num_get` extraction for unsigned long long, checking parsed values, returned iterator positions, locale/base handling, and `iostate` flags.

## Important APIs/data structures
Synopsis under test: `class num_get<charT, InputIterator> iter_type get(iter_type in, iter_type end, ios_base&, ios_base::iostate& err, unsigned long long& v) const;`. Important local declarations: `typedef std::num_get<char, cpp17_input_iterator<const char*> > F;`. Custom/helper structures: `my_facet`, `my_numpunct`, `p1`.

## Control flow
`main` creates a derived facet and `std::ios`, parses fixed character arrays through `f.get`, and asserts destination values, iterator positions, and error bits. Representative checks: `base(iter) == str+sizeof(str)-1)`; `err == ios.goodbit)`; `v == 0)`; `v == 1)`; `v == std::numeric_limits<unsigned long long>::max())`; `v == 0xFFFFFFFFFFFFFFFFULL)`

## Dependencies
Direct includes/dependencies visible in this listed source file: <locale>, <ios>, <cassert>, <streambuf>, "test_macros.h", "test_iterators.h".

## Integration points
Part of the libc++ numeric input locale conformance matrix; it connects `num_get` public members, virtual facet implementation, locale punctuation/name customization, iostream state, and iterator-adaptor tests.

## Risks
High-risk areas are partial token consumption, failbit/eofbit combinations, base autodetection, grouping validation, signed/unsigned overflow, boolalpha name matching, pointer conversion, and floating-point grammar.

## Test/build signals
This is a libc++ `.pass.cpp` test: successful build and execution with all `assert` checks passing is the signal.
