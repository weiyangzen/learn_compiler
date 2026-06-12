# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.numeric/locale.num.get/facet.num.get.members/get_long.pass.cpp

## Purpose
Exercises `std::num_get` extraction for long, checking parsed values, returned iterator positions, locale/base handling, and `iostate` flags.

## Important APIs/data structures
Synopsis under test: `class num_get<charT, InputIterator> iter_type get(iter_type in, iter_type end, ios_base&, ios_base::iostate& err, long& v) const; XFAIL: FROZEN-CXX03-HEADERS-FIXME See PR11871`. Important local declarations: `typedef std::num_get<char, cpp17_input_iterator<const char*> > F;`. Custom/helper structures: `my_facet`, `my_numpunct`, `p1`.

## Control flow
`main` creates a derived facet and `std::ios`, parses fixed character arrays through `f.get`, and asserts destination values, iterator positions, and error bits. Representative checks: `(ios.flags() & ios.basefield) == ios.dec)`; `ios.getloc().name() == "C")`; `base(iter) == str+3)`; `err == ios.goodbit)`; `v == 123)`; `base(iter) == str+4)`; `v == -123)`

## Dependencies
Direct includes/dependencies visible in this listed source file: <locale>, <ios>, <cassert>, <limits>, <streambuf>, "test_macros.h", "test_iterators.h".

## Integration points
Part of the libc++ numeric input locale conformance matrix; it connects `num_get` public members, virtual facet implementation, locale punctuation/name customization, iostream state, and iterator-adaptor tests.

## Risks
High-risk areas are partial token consumption, failbit/eofbit combinations, base autodetection, grouping validation, signed/unsigned overflow, boolalpha name matching, pointer conversion, and floating-point grammar. Annotated constraints: XFAIL: FROZEN-CXX03-HEADERS-FIXME.

## Test/build signals
This is a libc++ `.pass.cpp` test: successful build and execution with all `assert` checks passing is the signal. Test annotations: XFAIL: FROZEN-CXX03-HEADERS-FIXME.
