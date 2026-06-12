# Research: sources/gcc/libstdc++-v3/include/bits/locale_facets.h

## Purpose
`bits/locale_facets.h` is the main I/O-oriented locale facet implementation header for libstdc++. It defines character classification/conversion facets and numeric parsing/formatting facets that power standard stream extraction, insertion, and locale-aware convenience helpers.

## Important APIs/Data Structures
- `__ctype_abstract_base<_CharT>` plus concrete `ctype<_CharT>`, with explicit `char` and `wchar_t` specializations and `ctype_byname`.
- `__num_base`, which owns canonical numeric atom tables and float-format helper logic.
- `__numpunct_cache<_CharT>` and the `numpunct` / `numpunct_byname` facets.
- `num_get<_CharT, _InIter>` and `num_put<_CharT, _OutIter>`.
- Inline convenience wrappers `isspace`, `isdigit`, `toupper`, `tolower`, and related locale helpers.

## Control Flow
- Almost every public facet API is a thin wrapper that delegates to protected virtual `do_*` hooks, which is the primary extension mechanism for derived facets.
- `ctype` routes classification and case conversion through either specialized tables/algorithms (`char`, `wchar_t`) or abstract hook implementations.
- `numpunct` initialization populates caches holding grouping rules, decimal separators, boolean names, and widened numeric atom tables.
- `num_get` funnels parsing through `_M_extract_int` and `_M_extract_float`, using locale punctuation and grouping information to validate and interpret the input stream.
- `num_put` funnels formatting through `_M_insert_int` and `_M_insert_float`, then optionally groups digits and pads according to stream flags.
- The convenience free functions are simple adapters around `use_facet<ctype<_CharT>>`.

## Dependencies
- Pulls in `cwctype`, `cctype`, `bits/ctype_base.h`, `iosfwd`, `bits/ios_base.h`, `streambuf`, `bits/cpp_type_traits.h`, `ext/type_traits.h`, `ext/numeric_traits.h`, and `bits/streambuf_iterator.h`.
- Includes `bits/ctype_inline.h` for inline `ctype<char>` logic and `bits/locale_facets.tcc` for template member definitions.
- Tied to `localefwd.h`, locale core classes, and stream iterator infrastructure.

## Integration Points
- This header is central to `<locale>` and to iostream extraction/insertion behavior for numbers and character classification.
- `ctype`, `numpunct`, `num_get`, and `num_put` are consumed directly by `basic_ios`, formatted stream operators, and generic locale-aware algorithms.
- `*_byname` facets integrate with the C locale backend through `__c_locale` creation and destruction helpers.

## Risks
- Locale correctness here affects virtually every formatted I/O path, making semantic regressions user-visible immediately.
- Numeric parsing and grouping validation are subtle and interact with stream flags, locale punctuation, and long-double ABI compatibility paths.
- There are explicit ABI accommodation branches for alternate `long double` layouts, so signature or vtable changes are high risk.
- Cache initialization and specialization boundaries (`char` vs `wchar_t`) create platform-specific behavior differences.

## Test/Build Signals
- Strong signals include locale-aware numeric extraction/insertion tests, grouping validation, `boolalpha` behavior, `ctype` classification/case conversion, and `*_byname` locale switching.
- Build health depends on the companion inline/TCC headers being present and consistent with declarations in `localefwd.h`.
- Wide-character and alternate-long-double configurations deserve separate coverage because the header contains specialized and ABI-conditional paths for both.
