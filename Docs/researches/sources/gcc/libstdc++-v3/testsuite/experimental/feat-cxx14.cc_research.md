# Research: sources/gcc/libstdc++-v3/testsuite/experimental/feat-cxx14.cc

## Purpose
- Preprocessor smoke test that C++14 feature-test macros are exposed with the expected values once the corresponding standard headers are included.

## Important APIs/Data Structures
- Feature-test macros: __cpp_lib_integer_sequence, __cpp_lib_exchange_function, __cpp_lib_tuples_by_type, __cpp_lib_make_unique, __cpp_lib_transparent_operators, __cpp_lib_result_of_sfinae, __cpp_lib_integral_constant_callable, __cpp_lib_transformation_trait_aliases, __cpp_lib_chrono_udls, __cpp_lib_string_udls, __cpp_lib_complex_udls, __cpp_lib_generic_associative_lookup, __cpp_lib_null_iterators, __cpp_lib_robust_nonmodifying_seq_ops, __cpp_lib_quoted_string_io, __cpp_lib_shared_timed_mutex, __cpp_lib_is_final, __cpp_lib_is_null_pointer, __cpp_lib_make_reverse_iterator
- Header surface under probe: <utility>, <tuple>, <memory>, <functional>, <type_traits>, <chrono>, <string>, <complex>, <algorithm>, <iomanip>
- No runtime data structures exist; the preprocessor and header declarations are the contract under test

## Control Flow
- Control flow is compile-time only: including the listed headers and evaluating feature-test macro conditions is enough to pass or fail the test.

## Dependencies
- Direct includes: <utility>, <tuple>, <memory>, <functional>, <type_traits>, <chrono>, <string>, <complex>, <algorithm>, <iomanip>, <shared_mutex>, <map>
- DejaGnu directives: // { dg-do preprocess { target c++14 } }; // { dg-add-options no_pch }

## Integration Points
- Integrated through the libstdc++ DejaGnu testsuite: directives in the source decide whether the file is compiled, run, or only preprocessed.
- These probes integrate with the feature-test macro contract documented for standard and experimental headers, catching accidental macro drift.

## Risks
- Preprocess-only probes catch declaration and macro regressions but cannot validate runtime semantics or ODR/linkage issues.

## Test/Build Signals
- Primary harness mode: `preprocess`.
- Build/target gates: // { dg-do preprocess { target c++14 } }; // { dg-add-options no_pch }
