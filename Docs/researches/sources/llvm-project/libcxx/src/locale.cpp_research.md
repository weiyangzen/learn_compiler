# Research: sources/llvm-project/libcxx/src/locale.cpp

## Purpose
This file is libc++'s out-of-line implementation for `std::locale` and the standard locale facets. It provides the shared locale implementation object, facet reference management, locale category composition, C-locale-backed by-name facets, character conversion facets, numeric punctuation and formatting helpers, time and money locale storage, messages facets, and explicit template instantiations needed by the library ABI.

## Important APIs/data structures
Important public-facing definitions include `locale`, `locale::facet`, `locale::id`, `collate_byname`, `ctype`, `ctype_byname`, `codecvt`, `numpunct`, `numpunct_byname`, `time_get`, `time_put`, `moneypunct_byname`, `money_get`, `money_put`, and `messages`. The internal `locale::__imp` owns a vector of facet pointers plus a locale name string and implements `install`, `use_facet`, `has_facet`, reference counting, and locale category replacement. Helper structures include `__libcpp_unique_locale` for owning platform locale handles, `releaser` and `make` for exception-safe facet construction, C-locale storage for time names, UTF conversion helpers, and formatting helpers such as `__num_get_base`, `__num_put_base`, and `__check_grouping`.

## Control flow
`locale::__imp` constructors build either the classic "C" locale, a named locale, a copy of another implementation, or a composed locale from another locale/category/facet. Construction installs facets by category and transfers ownership into the facet vector only after creation succeeds. Locale objects acquire and release the shared implementation; `locale::classic()` and the global locale use static `__no_destroy` storage. Facet calls dispatch through virtual `do_*` methods: collation delegates to locale-specific string transforms, ctype tests and case conversion use either C tables or locale APIs, codecvt performs multibyte/Unicode conversions while reporting `ok`, `partial`, `error`, or `noconv`, numeric helpers prepare parse/format metadata, and time/money facets lazily initialize locale-specific pattern data.

## Dependencies
The file depends on libc++ headers for locale, string, vector, memory, mutex-like support, formatting internals, and ABI annotations. It also depends heavily on platform locale shims exposed through `__locale`, C library functions such as `strftime`/`wcsftime`-style behavior, and conditional wide-character support. It uses generated or header-defined facet declarations and must match their ABI exactly.

## Integration points
This is the central implementation behind `<locale>`, stream extraction/insertion, `std::use_facet`, `std::has_facet`, `std::codecvt`, string/number/time/money parsing and formatting, and older `wstring_convert`/codecvt use. `ios_base` and iostream formatting rely on the numeric, time, monetary, ctype, and codecvt facets installed here. Regex and other library components also depend on locale classification behavior.

## Risks
Facet lifetime and category composition are high-risk because installed facets are shared and reference-counted across locale copies. Locale-name composition must preserve standard category names or user-visible `locale::name()` behavior changes. Unicode conversion paths are dense and sensitive to surrogate handling, endianness, maximum code point checks, `mbstate_t`, partial output buffers, and deprecated codecvt ABI compatibility. Platform locale APIs vary widely, so changes can regress non-POSIX, Windows, EBCDIC, or no-wide-character configurations. Explicit instantiations at the end are ABI-significant.

## Test/build signals
Useful signals include building libc++ with and without wide characters, threads, exceptions, and platform locale backends. Runtime tests should cover `locale::classic`, named locale construction, category composition, `use_facet`/`has_facet`, stream numeric formatting/parsing, ctype classification, collation, UTF-8/UTF-16/UTF-32 codecvt edge cases, time and money formatting, and ABI tests for exported facets and template instantiations.
