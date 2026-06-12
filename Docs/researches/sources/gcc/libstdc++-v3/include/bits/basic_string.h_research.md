# Research: sources/gcc/libstdc++-v3/include/bits/basic_string.h

## Purpose
This header defines `std::basic_string` for the C++11 ABI path and the surrounding non-member string utilities that make `<string>` usable. It covers storage management, constructors, mutation/search/comparison APIs, relational operators, stream integration, and numeric string conversions such as `stoi` and `to_string`. When `_GLIBCXX_USE_CXX11_ABI` is false the header defers to `cow_string.h`, so this file is specifically the modern non-copy-on-write implementation.

## Important APIs/data structures
- `template<typename _CharT, typename _Traits, typename _Alloc> class basic_string`: the core container type with standard typedefs, iterators, `npos`, and the full string API surface.
- `_Alloc_hider`: empty-base-optimization wrapper that stores the allocator base plus the active data pointer `_M_p`.
- Object layout fields:
  - `_M_dataplus`: allocator plus current data pointer.
  - `_M_string_length`: current logical length.
  - local/heap storage union: `_M_local_buf[_S_local_capacity + 1]` for small-string optimization and `_M_allocated_capacity` for heap-backed strings.
- Allocation helpers:
  - `_S_allocate`, `_S_allocate_at_least`
  - `_M_create_plus`, `_M_create_and_place`, `_M_create`
  - `_M_dispose`, `_M_destroy`
- Construction helpers:
  - `_M_construct` overloads for input iterators, forward iterators, fill construction, raw pointer blocks, and C++23 move-substring construction.
  - `_M_construct_aux` and `_M_construct_aux_2` handle the historical iterator-vs-integer dispatch path.
- Mutation helpers:
  - `_M_assign`, `_M_mutate`, `_M_erase`
  - `_M_replace_aux`, `_M_replace`, `_M_replace_dispatch`, `_M_append`
- Search/comparison helpers:
  - `_S_compare` clamps a size difference into `int`.
  - `find`, `rfind`, `compare`, `starts_with`, `ends_with`, `contains`, `substr`, and optional `subview`.
- Interop helpers:
  - `__sv_type`, `_If_sv`, `_S_to_string_view`, `__sv_wrapper` gate `string_view`-based overloads.
  - `__str_concat` centralizes many `operator+` overloads.
- Numeric conversions in the trailing section:
  - `stoi`, `stol`, `stoul`, `stoll`, `stoull`, `stof`, `stod`, `stold`
  - integer and floating `to_string`
  - `to_wstring` wrappers built on `to_string`

## Control flow
- Inclusion is feature-gated. The header conditionally pulls in `string_view`, ranges support, and `charconv` based on feature macros and C++ version, then chooses between `cow_string.h` and the C++11 ABI implementation.
- String construction begins with local-buffer initialization for empty objects. Constructors route to `_M_construct` variants depending on source category:
  - raw character sources and forward iterators use known-length or forward-iterator paths,
  - input iterators use a separate streaming-style path,
  - substring constructors validate with `_M_check` and limit lengths with `_M_limit`.
- Storage selection is split between local SSO storage and heap allocation:
  - `_M_is_local()` tests whether `_M_data()` points at `_M_local_buf`,
  - `_M_create_and_place()` allocates heap storage and records capacity,
  - `_M_set_length()` always writes the trailing null terminator before updating length.
- Mutating public operations mostly funnel into a few private helpers:
  - append/insert/assign/replace overloads normalize arguments,
  - `_M_replace` or `_M_replace_aux` perform the core splice/grow logic,
  - `_M_mutate` handles resizing and relocation when a replacement changes length,
  - `_M_erase` covers shrinking removals.
- Read-only operations are layered:
  - `find` overloads normalize to `(pointer, pos, count)` forms,
  - `compare` computes a prefix comparison via `traits_type::compare`, then uses `_S_compare` if prefixes match,
  - `starts_with`, `ends_with`, and `contains` delegate to `basic_string_view`.
- Non-member concatenation chooses between constructing a new string via `__str_concat` and mutating an rvalue operand in place when allocator/capacity conditions permit.
- Numeric conversions at the end split in two directions:
  - parsing functions call `__gnu_cxx::__stoa` with C library entry points,
  - integer `to_string` computes exact output length with `__detail::__to_chars_len` and fills with `__detail::__to_chars_10_impl`; newer floating `to_string` loops with `std::to_chars` until the buffer is large enough.

## Dependencies
- Direct includes in this file:
  - `<ext/alloc_traits.h>`
  - `<debug/debug.h>`
  - `<initializer_list>` when `__cplusplus >= 201103L`
  - `<bits/version.h>`
  - `<string_view>` when `__glibcxx_string_view`
  - `<bits/ranges_algobase.h>` and `<bits/ranges_util.h>` when C++23 ranges support is enabled
  - `<charconv>` when `__glibcxx_to_string >= 202306L`
  - `<ext/string_conversions.h>` and `<bits/charconv.h>` in the trailing numeric conversion section
- Semantic dependencies visible in the code:
  - allocator machinery from `__gnu_cxx::__alloc_traits`
  - `char_traits` methods for copy/compare/length/assignment
  - debug assertion hooks such as `__glibcxx_requires_string`
  - stream insertion/extraction support through `basic_istream`, `basic_ostream`, and `__ostream_insert`
  - C library parsers like `strtol`, `strtod`, `strtoll`, and relatives

## Integration points
- `<string>` is the public header name for this implementation header.
- `basic_string` is parameterized on `_Traits` and `_Alloc`, so it integrates directly with custom character traits and allocators.
- `basic_string_view` overloads make the type interoperate with view-based APIs without forcing copies.
- The ranges constructor and append/replace helpers integrate with C++23 ranges when enabled.
- Stream operators and `getline` connect the type to iostreams.
- The `stoi`/`to_string` family makes this header a bridge between text storage and numeric conversion facilities; the newer floating `to_string` path depends on `<charconv>`.

## Risks
- This header is ABI-sensitive. The `_Alloc_hider`, SSO union, and compatibility stubs such as `_S_allocate` and `_M_create` explicitly preserve layout/ABI constraints; changes here can silently break binary compatibility.
- The implementation relies on subtle invariants:
  - `_M_set_length` must maintain the trailing null terminator,
  - `_M_is_local` assumes local-buffer strings never exceed `_S_local_capacity`,
  - allocator propagation and move/copy behavior must stay consistent across constructors and `operator+`.
- Feature-macro branching is extensive. Different language modes and library configuration macros expose materially different overload sets and control paths, increasing the risk of configuration-specific regressions.
- Null-pointer handling is intentionally asymmetric: construction from `const _CharT*` rejects null when length is nonzero, while many overloads trust `traits_type::length` after `__glibcxx_requires_string`.
- The file mixes declaration-heavy inline code with out-of-line helper declarations, so behavior can depend on matching definitions elsewhere; analysis from this header alone cannot verify every mutation path.

## Test/build signals
- Build-time feature signals are explicit:
  - C++11 gates the entire modern implementation.
  - `__glibcxx_string_view`, `__glibcxx_containers_ranges`, `__glibcxx_to_string`, and `__glibcxx_string_subview` enable newer overload families.
  - `_GLIBCXX_USE_CXX11_ABI` selects this implementation vs. `cow_string.h`.
- There are compile-time sanity checks:
  - in C++20 mode `_CharT` must be trivially copyable, trivially default constructible, and standard-layout,
  - `_CharT` must match both `_Traits::char_type` and `_Alloc::value_type`.
- Debug/build instrumentation is visible through `debug/debug.h`, `__glibcxx_requires_string`, and a number of `constexpr`/`noexcept` annotations that encode expected compile-time and exception behavior.
- Numeric conversion code shows fallback-sensitive build behavior through macros like `_GLIBCXX_USE_C99_STDLIB`, `_GLIBCXX_HAVE_STRTOF`, and `_GLIBCXX_HAVE_STRTOLD`.
