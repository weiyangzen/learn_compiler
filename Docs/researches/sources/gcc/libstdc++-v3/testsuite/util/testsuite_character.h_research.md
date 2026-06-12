# Research: sources/gcc/libstdc++-v3/testsuite/util/testsuite_character.h

## Purpose
Provides synthetic character, integer, and state types plus locale facet specializations used to exercise `char_traits`, `codecvt`, `ctype`, numeric punctuation, and monetary punctuation code paths with nonstandard character representations. The file is a stress harness for libstdc++ locale machinery rather than a production character abstraction.

## Important APIs/data structures
- `__gnu_test::pod_int`, `pod_state`: small POD helper types with comparison and arithmetic operators so they satisfy numeric and algorithm requirements.
- `__gnu_test::pod_char`, `pod_uchar`, `pod_ushort`, `pod_uint`: aliases of `__gnu_cxx::character<...>` instantiated with alternate value/state types.
- Specialized `__gnu_cxx::character::from` and `to` conversions for `pod_char` and `pod_uchar`.
- `std::codecvt<__gnu_test::pod_uchar, char, __gnu_test::pod_state>`: stateful conversion facet implementing custom `do_out`, `do_in`, `do_unshift`, `do_length`, `do_encoding`, `do_always_noconv`, and `do_max_length`.
- `std::ctype<__gnu_test::pod_uchar>`: mostly inert classification/widen/narrow facet for alternate character tests.
- `std::numpunct<__gnu_test::pod_uint>` and `std::moneypunct<__gnu_test::pod_uint>` specializations: minimal facet implementations for formatting/parsing tests.
- Locale facet `id` objects and other related specializations are declared here and depend on definitions elsewhere in the build.

## Control flow
- Primitive operators on `pod_int` and `pod_state` make the fake types usable in generic algorithms.
- `codecvt::do_out` XORs current state with each internal character, emits 2 or 3 external bytes depending on a state bit, and updates state after each character.
- `codecvt::do_in` reverses that transform, treating bytes with top bits set as unshift markers that partially clear state.
- `codecvt::do_unshift` drains state bits into an external unshift sequence and reports `ok`, `partial`, or `error`.
- `do_length` walks an external buffer using the same state-sensitive framing rules to count how many external bytes correspond to up to `max` internal characters.
- `ctype` functions intentionally return trivial classifications and identity case transforms while still exercising facet dispatch and widening/narrowing hooks.
- `numpunct` and `moneypunct` virtuals return default-constructed values so tests can instantiate and query facets for unusual character types without depending on localized formatting data.

## Dependencies
- Standard headers: `<climits>`, `<string>`, `<locale>`, `<algorithm>`.
- GNU extension: `<ext/pod_char_traits.h>` for `__gnu_cxx::character`.
- Relies on libstdc++ internal facet bases such as `__codecvt_abstract_base` and `__ctype_abstract_base`.

## Integration points
- Included by locale/codecvt/numpunct/moneypunct tests that need custom character/state types.
- Couples directly to the locale facet registration system through `static locale::id id`.
- Its conversion rules are intentionally odd so tests can validate state persistence, partial conversions, and unshift behavior across facet calls.

## Risks
- Behavior is tightly coupled to libstdc++ locale internals and extension types, so portability outside this testsuite is poor.
- Stateful conversion logic is easy to misuse in tests if state objects are not preserved across calls.
- The file mixes declarations and definitions of standard-library specializations; ODR problems are possible if tests duplicate conflicting facet definitions.

## Test/build signals
- Pure header with extensive inline definitions, so failures usually show up as compile/link issues in locale tests.
- C++11 gates enable additional helpers such as `pod_int::operator++`.
- Presence of `locale::id` declarations and specialized facet classes indicates tests must be linked with supporting facet-id definitions from the same testsuite build.
