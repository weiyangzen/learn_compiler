# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.numeric/locale.num.get/facet.num.get.members/test_neg_one.pass.cpp

## Purpose
Exercises `std::num_get` extraction for neg one, checking parsed values, returned iterator positions, locale/base handling, and `iostate` flags.

## Important APIs/data structures
Synopsis under test: `class num_get<charT, InputIterator> iter_type get(iter_type in, iter_type end, ios_base&, ios_base::iostate& err, unsigned int& v) const;`. Important local declarations: `typedef std::num_get<char, cpp17_input_iterator<const char*> > F;`; `typedef typename std::make_signed<T>::type SignedT;`. Custom/helper structures: `my_facet`, `p1`.

## Control flow
`main` creates a derived facet and `std::ios`, parses fixed character arrays through `f.get`, and asserts destination values, iterator positions, and error bits. Representative checks: `ss << value)`; `base(iter) == str+sizeof(str)-1)`; `err == ios.goodbit)`; `v == T(-1))`; `err == ios.failbit)`; `v == 0)`; `base(iter) == str+size)`

## Dependencies
Direct includes/dependencies visible in this listed source file: <limits>, <locale>, <ios>, <cassert>, <streambuf>, <sstream>, <type_traits>, "test_iterators.h", "test_macros.h".

## Integration points
Part of the libc++ numeric input locale conformance matrix; it connects `num_get` public members, virtual facet implementation, locale punctuation/name customization, iostream state, and iterator-adaptor tests.

## Risks
High-risk areas are partial token consumption, failbit/eofbit combinations, base autodetection, grouping validation, signed/unsigned overflow, boolalpha name matching, pointer conversion, and floating-point grammar.

## Test/build signals
This is a libc++ `.pass.cpp` test: successful build and execution with all `assert` checks passing is the signal.
