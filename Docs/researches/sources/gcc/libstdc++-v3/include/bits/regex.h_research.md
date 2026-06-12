# Research: sources/gcc/libstdc++-v3/include/bits/regex.h

## Purpose
This is the main public-facing internal header behind `<regex>`. It defines the traits object, the regex object, match result containers, iterators over matches/tokens, and the algorithm entry points for matching, searching, and replacing.

## Important APIs and Data Structures
- `std::regex_traits<_Ch_type>` owns locale-sensitive translation, collation, class lookup, and digit conversion behavior.
- `std::basic_regex<_Ch_type, _Rx_traits>` stores syntax flags, an imbued locale, and a shared pointer to the compiled internal automaton.
- `std::sub_match<_BiIter>` models one matched span and supports comparison and string conversion.
- `std::match_results<_BiIter, _Alloc>` stores full-match, capture, unmatched, prefix, and suffix slices in a vector-backed layout.
- Non-member algorithms include `regex_match`, `regex_search`, and `regex_replace`.
- Iteration helpers `regex_iterator` and `regex_token_iterator` repeatedly invoke search operations over an input range.
- Internal bridge `__detail::__regex_algo_impl` dispatches into executor implementations.

## Control Flow
- `basic_regex` constructors and `assign` overloads funnel into `_M_compile`, which instantiates `__detail::_Compiler` and stores the resulting shared NFA.
- `regex_match` and `regex_search` pass input ranges, match flags, and the compiled regex to `__regex_algo_impl`; exact vs prefix semantics are represented by a boolean mode.
- `match_results` switches between “not ready”, “failed match”, and “successful match with captures” using a fixed trailing layout for unmatched/prefix/suffix entries.
- `regex_iterator` repeatedly calls `regex_search` and advances until no more matches exist.
- `regex_token_iterator` layers token selection over `regex_iterator`, including the special `-1` mode for split-style unmatched fields.

## Dependencies
- Uses iterator concepts in C++20, RTTI-dependent code for parts of `regex_traits::transform_primary`, and includes the out-of-line implementation file `bits/regex.tcc`.
- Depends on the internal compiler, automaton, scanner, executor, constants, and error layers through declarations and `tcc` inclusion.
- Relies on locale facets such as `ctype` and `collate`, `shared_ptr`, `vector`, iterator traits, and string facilities.

## Integration Points
- This header is the center of the regex subsystem and ties the public API to the internal pipeline `scanner -> compiler -> NFA -> executor`.
- `basic_regex` exposes the compiled form to `__detail::_Executor` and `__regex_algo_impl` through friendship.
- `regex_traits` behavior feeds directly into bracket classes, collating elements, case folding, and word-boundary logic in the internal headers.
- `regex_iterator` and `regex_token_iterator` are the user-visible adapters built entirely on top of the search API.

## Risks
- `regex_traits::transform_primary` is explicitly marked as incomplete/TODO and conditioned on RTTI/platform behavior, so locale-sensitive collation semantics are a known weak point.
- Locale changes via `basic_regex::imbue` invalidate the compiled automaton by resetting it, which is correct but easy to overlook.
- The API prevents matches against temporary strings in overloads that would return iterators into destroyed storage; removing those deleted overloads would reintroduce dangling iterators.
- This file is large and version-sensitive, mixing C++11-era APIs with newer iterator/sentinel and comparison features, so ABI and overload resolution regressions are plausible.

## Test and Build Signals
- The file includes `bits/regex.tcc`, indicating significant behavior lives in template implementation code not shown here.
- There are explicit defect-report references for temporary string safety and assign defaults, which should map to regression tests.
- Several paths are gated by language mode (`__cplusplus >= 202002L`, three-way comparison support, deduction guides), so matrix testing across standards is important.
