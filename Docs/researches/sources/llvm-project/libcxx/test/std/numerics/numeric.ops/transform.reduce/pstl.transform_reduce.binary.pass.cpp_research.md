# Research: sources/llvm-project/libcxx/test/std/numerics/numeric.ops/transform.reduce/pstl.transform_reduce.binary.pass.cpp

## Purpose
Conformance coverage for `std::transform_reduce`, including unary or binary transform forms, custom reductions, return type behavior, and execution-policy coverage where present.

## Important APIs/Data Structures
- Observed standard-library APIs: `std::begin`, `std::data`, `std::end`, `std::is_same_v`, `std::pair`, `std::plus`, `std::size`, `std::transform_reduce`, `std::vector`.
- Primary includes: `cassert`, `numeric`, `vector`, `MoveOnly.h`, `test_execution_policies.h`, `test_iterators.h`, `test_macros.h`, `type_algorithms.h`.
- Uses libc++ iterator test adapters to exercise category-specific overload requirements rather than only raw pointers.
- Uses libc++ execution-policy test infrastructure to instantiate policy overloads across supported policy objects.
- Includes `MoveOnly` to verify algorithms do not accidentally require copyability beyond the tested contract.
- Uses `test_macros.h` for dialect feature gates, constexpr-test macros, and implementation configuration probes.
- `std::vector` provides variable-size ranges for policy or statistical tests.
- `MoveOnly` values exercise non-copyable value handling.

## Control Flow
- Entrypoints/helper calls visible in the file: `main`.
- The file combines 5 runtime assertion sites with 2 compile-time assertion sites.
- Type-list iteration expands the same checks across multiple iterator, value, or policy instantiations.
- `main` invokes helper templates that build fixed inputs, call the numeric algorithm or arithmetic function, and validate returned values and output ranges.

## Dependencies
- Depends on the libc++ test runner compiling and executing this `.pass.cpp` file.
- Local test-support headers: `MoveOnly.h`, `test_execution_policies.h`, `test_iterators.h`, `test_macros.h`, `type_algorithms.h`.
- Standard headers under direct test/support: `<cassert>`, `<numeric>`, `<vector>`.
- Located under libc++ standard numerics tests, so it integrates with the LLVM lit/libc++ conformance suite for that subclause.

## Integration Points
- Connects `std::transform_reduce` to libc++ algorithm implementation coverage for iterator adaptation, return-type preservation, and constexpr availability.
- The test is part of the `std/numerics/numeric.ops` tree and protects conformance of `<numeric>` overloads used by downstream C++ programs.

## Risks
- Iterator-wrapper coverage can expose accidental reliance on stronger iterator categories than the standard requires.

## Test/Build Signals
- Lit directives: `UNSUPPORTED: c++03, c++11, c++14`; `UNSUPPORTED: libcpp-has-no-incomplete-pstl`.
- Expected signal: file compiles and `main` returns zero after all assertions pass.

## Source Notes
- `UNSUPPORTED: c++03, c++11, c++14`
- `UNSUPPORTED: libcpp-has-no-incomplete-pstl`
- `<numeric>`
- `template<class ExecutionPolicy,`
- `class ForwardIterator1, class ForwardIterator2, class T>`
- `T transform_reduce(ExecutionPolicy&& exec,`
- `ForwardIterator1 first1, ForwardIterator1 last1,`
- `ForwardIterator2 first2,`
