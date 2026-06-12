# Research: sources/llvm-project/libcxx/test/std/re/re.alg/re.alg.replace/zero_length_matches.pass.cpp

## Purpose
This test verifies that `std::regex_replace` handles zero-length matches correctly without skipping required replacement positions or looping forever.

## Important APIs/Data Structures
The file uses `std::regex_replace`, `std::regex`, `std::string`, and direct `assert` comparisons against returned strings. Patterns include the empty regex, `X*`, `X{0,3}`, and `C*`.

## Control Flow
`main` checks zero-length replacements before, between, and after characters in `"abc"`. It then verifies multi-character replacement strings, empty replacement strings, empty input, and a mixed case where `C*` produces both zero-length and nonzero matches in `"abCabCa"`.

## Dependencies
The file includes `<cassert>`, `<regex>`, `<string>`, and `test_macros.h`.

## Integration Points
This exercises the replacement loop's advancement rules after empty matches. It is important for all overloads because the same internal algorithm must avoid infinite loops and preserve standard replacement positions.

## Risks
A naive loop can repeatedly replace the same empty match forever, or advance too far and miss positions. Mixed zero/nonzero matches are especially useful for catching incorrect advancement.

## Test/Build Signals
This runtime `.pass.cpp` test passes when returned strings exactly match the expected placement of replacements around zero-length matches.
