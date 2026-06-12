# Research: sources/llvm-project/libcxx/test/std/re/re.alg/re.alg.search/awk.pass.cpp

## Purpose
This large conformance test validates `std::regex_search` with `std::regex_constants::awk`. Unlike `regex_match`, it verifies substring matching and correct prefix/suffix state for partial matches.

## Important APIs/Data Structures
The file uses `std::regex_search`, `std::regex`, `std::wregex`, `std::cmatch`, `std::wcmatch`, `std::match_results`, `std::regex_constants::awk`, `match_continuous`, `nosubs`, and a `bidirectional_iterator` wrapper.

## Control Flow
`main` is a long list of scoped assertions. It covers literal search, failed search, partial matches with matched prefixes/suffixes, `match_continuous`, captures, anchors, wildcards, zero-length search matches, counted repetition, alternation, bracket classes, POSIX character classes, collating/equivalence elements, char and wchar variants, and custom iterator-range search.

## Dependencies
The file includes `<regex>`, `<cassert>`, `test_macros.h`, and `test_iterators.h`. It uses `std::regex_traits<char>::length` and `std::char_traits` for expected boundaries.

## Integration Points
This integrates AWK grammar parsing with the search algorithm, which must scan forward and then populate `match_results` relative to the original input. It also verifies shared behavior for wide-character and iterator overloads.

## Risks
Search semantics are more error-prone than full match because prefix/suffix `matched` flags and positions differ by where the match starts. Zero-length matches and anchors can easily produce off-by-one or infinite-loop issues.

## Test/Build Signals
This runtime `.pass.cpp` test passes when AWK regex search finds the expected earliest matches and reports correct submatch lengths, positions, prefixes, and suffixes across char, wchar, and wrapped iterators.
