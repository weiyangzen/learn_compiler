# Research: sources/gcc/libstdc++-v3/testsuite/experimental/feat-char8_t.cc

## Purpose
- Preprocessor feature test that checks the `__cpp_lib_char8_t` macro value when `-fchar8_t` is enabled and the relevant standard headers are included.

## Important APIs/Data Structures
- Feature-test macros: __cpp_lib_char8_t
- Header surface under probe: <atomic>, <filesystem>, <istream>, <limits>, <locale>, <ostream>, <string>, <string_view>
- No runtime data structures exist; the preprocessor and header declarations are the contract under test

## Control Flow
- Control flow is compile-time only: including the listed headers and evaluating feature-test macro conditions is enough to pass or fail the test.

## Dependencies
- Direct includes: <atomic>, <filesystem>, <istream>, <limits>, <locale>, <ostream>, <string>, <string_view>
- DejaGnu directives: // { dg-do preprocess { target c++11 } }; // { dg-options "-fchar8_t" }; // { dg-add-options no_pch }

## Integration Points
- Integrated through the libstdc++ DejaGnu testsuite: directives in the source decide whether the file is compiled, run, or only preprocessed.
- These probes integrate with the feature-test macro contract documented for standard and experimental headers, catching accidental macro drift.

## Risks
- Preprocess-only probes catch declaration and macro regressions but cannot validate runtime semantics or ODR/linkage issues.

## Test/Build Signals
- Primary harness mode: `preprocess`.
- Build/target gates: // { dg-do preprocess { target c++11 } }; // { dg-options "-fchar8_t" }; // { dg-add-options no_pch }
