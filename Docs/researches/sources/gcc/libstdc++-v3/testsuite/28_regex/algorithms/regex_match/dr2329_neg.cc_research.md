# Research: sources/gcc/libstdc++-v3/testsuite/28_regex/algorithms/regex_match/dr2329_neg.cc

## Purpose
- This regex regression test targets `std::regex_match`, concentrating on regex grammar acceptance and full-match semantics.

## Important APIs/Data Structures
- Helper entry points: `test01`.
- Key library APIs under test include `regex_match`.

## Control Flow
- The translation unit is compile-only: there is no runtime driver and successful compilation is itself part of the assertion.
- Expected diagnostics in DejaGnu directives are part of the contract and define the intended compiler-visible behavior.

## Dependencies
- Primary standard headers: `<regex>`.

## Integration Points
- The file is integrated into the `libstdc++-v3` DejaGnu testsuite and uses source-local directives to declare how it should be built or run.
- It contributes to the regex algorithm matrix, pairing one grammar or defect case with the common `regex_match` algorithm contract.

## Risks
- Regex behavior is vulnerable to parser corner cases, grammar differences, and exception-code drift for invalid expressions.

## Test/Build Signals
- DejaGnu directives: `// { dg-do compile { target c++11 } }`, `// { dg-timeout-factor 2 }`, `regex_match(std::string{}, m, std::regex{"."}); // { dg-error "deleted" }`.
