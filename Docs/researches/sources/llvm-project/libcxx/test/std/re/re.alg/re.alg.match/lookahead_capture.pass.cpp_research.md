# Research: sources/llvm-project/libcxx/test/std/re/re.alg/re.alg.match/lookahead_capture.pass.cpp

## Purpose
This test verifies that ECMAScript lookahead assertions do not discard capture groups. Captures inside positive and negative lookaheads must still affect `mark_count` and `match_results` layout.

## Important APIs/Data Structures
The file uses `std::regex`, `std::smatch`, `std::regex_match`, `std::regex::mark_count`, and submatch indexing through `m[n]`. The patterns combine positive lookahead `(?=...)`, negative lookahead `(?!...)`, nested lookahead, and ordinary captures.

## Control Flow
`main` runs five scoped cases. Each creates a regex, asserts the expected `mark_count`, matches a small string, checks `m.size()`, and validates each submatch. Negative lookahead captures that do not participate are expected to appear as empty strings.

## Dependencies
The file includes `<regex>`, `<cassert>`, `test_macros.h`, and `test_iterators.h`. The test data is inline `std::string` input.

## Integration Points
It targets the ECMAScript assertion parser and executor, plus the capture bookkeeping shared by `std::match_results`. It is important for compatibility with JavaScript-style regular expression capture numbering.

## Risks
Capture groups inside assertions are easy to omit from `mark_count` or to clear incorrectly after assertion evaluation. Nested lookahead introduces additional risk around capture lifetime and numbering.

## Test/Build Signals
This runtime `.pass.cpp` test passes when assertion captures are counted and reported exactly, including empty nonparticipating captures from successful negative lookahead paths.
