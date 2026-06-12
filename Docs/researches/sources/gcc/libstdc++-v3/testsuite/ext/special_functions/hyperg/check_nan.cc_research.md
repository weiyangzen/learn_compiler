# Research: sources/gcc/libstdc++-v3/testsuite/ext/special_functions/hyperg/check_nan.cc

## Purpose

This file is a libstdc++ testsuite runtime check for the GNU extension hypergeometric special functions. Its specific goal is to verify that `__gnu_cxx::hyperg`, `__gnu_cxx::hypergf`, and `__gnu_cxx::hypergl` propagate NaN inputs instead of producing finite values or trapping when any one of the four parameters is NaN. The test is limited to argument-domain behavior; it does not validate numeric accuracy for non-NaN inputs.

## Important APIs And Data Structures

- `__gnu_cxx::hyperg`, `__gnu_cxx::hypergf`, and `__gnu_cxx::hypergl` are the primary APIs under test. They represent the GNU libstdc++ extension entry points for the hypergeometric function and are invoked with `float`, `double`, and `long double` operands ([check_nan.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/libstdc++-v3/testsuite/ext/special_functions/hyperg/check_nan.cc:48), [check_nan.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/libstdc++-v3/testsuite/ext/special_functions/hyperg/check_nan.cc:82), [check_nan.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/libstdc++-v3/testsuite/ext/special_functions/hyperg/check_nan.cc:116), [check_nan.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/libstdc++-v3/testsuite/ext/special_functions/hyperg/check_nan.cc:150)).
- `std::numeric_limits<T>::quiet_NaN()` is used to synthesize quiet NaN test inputs for each floating-point width ([check_nan.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/libstdc++-v3/testsuite/ext/special_functions/hyperg/check_nan.cc:32), [check_nan.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/libstdc++-v3/testsuite/ext/special_functions/hyperg/check_nan.cc:70), [check_nan.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/libstdc++-v3/testsuite/ext/special_functions/hyperg/check_nan.cc:108), [check_nan.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/libstdc++-v3/testsuite/ext/special_functions/hyperg/check_nan.cc:146)).
- `std::isnan` from `<cmath>` is the oracle used to validate outputs ([check_nan.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/libstdc++-v3/testsuite/ext/special_functions/hyperg/check_nan.cc:54)).
- `VERIFY` from `<testsuite_hooks.h>` is the libstdc++ testsuite assertion macro. A failed predicate marks the test as failed at runtime rather than through a custom output format ([check_nan.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/libstdc++-v3/testsuite/ext/special_functions/hyperg/check_nan.cc:54)).
- The effective data model is four scalar parameters per test case: `a`, `b`, `c`, and `x` for the hypergeometric call, each duplicated in `float`, `double`, and `long double` forms. There are no custom structs or containers.

## Control Flow

- The file defines four standalone test functions, `test01` through `test04`, each covering one NaN-injection position:
  - `test01` sets the first parameter `a` to NaN.
  - `test02` sets the second parameter `b` to NaN.
  - `test03` sets the third parameter `c` to NaN.
  - `test04` sets the fourth parameter `x` to NaN.
- Inside each test function, the non-NaN operands are fixed to simple constants (`2`, `10`, `3`, and `0.5`) so the only changing variable is which argument carries NaN.
- Each test executes five calls:
  - `__gnu_cxx::hyperg` with `float`
  - `__gnu_cxx::hypergf`
  - `__gnu_cxx::hyperg` with `double`
  - `__gnu_cxx::hyperg` with `long double`
  - `__gnu_cxx::hypergl`
- The outputs are immediately checked with `VERIFY(std::isnan(...))`, so the test only passes if every overload returns a NaN result for the chosen input permutation.
- `main()` invokes all four test functions in sequence and returns `0` if none of the `VERIFY` checks fail ([check_nan.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/libstdc++-v3/testsuite/ext/special_functions/hyperg/check_nan.cc:165)).

## Dependencies

- `<cmath>` supplies `std::isnan` and, in practice, the declarations needed for the special-function interfaces when enabled by the test configuration ([check_nan.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/libstdc++-v3/testsuite/ext/special_functions/hyperg/check_nan.cc:26)).
- `<testsuite_hooks.h>` provides the libstdc++ testsuite assertion and failure-reporting hooks ([check_nan.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/libstdc++-v3/testsuite/ext/special_functions/hyperg/check_nan.cc:27)).
- The dg directives at the top are operational dependencies on the GCC testsuite harness:
  - `dg-do run` means the test must be compiled and executed, not just compiled.
  - `dg-require-c-std ""` ensures the required C library support is present.
  - `dg-options "-D__STDCPP_WANT_MATH_SPEC_FUNCS__"` enables the special math function declarations.
  - `dg-add-options ieee` requests IEEE floating-point behavior, which matters for predictable NaN semantics.
  - `dg-skip-if` excludes strict standard dialect modes where these GNU extensions are unavailable.

## Integration Points

- This file integrates with the libstdc++ testsuite driver through DejaGnu `dg-*` annotations, so it is discovered and executed as part of the special-functions regression suite rather than through a standalone build system.
- It validates the contract between the public extension API surface in `__gnu_cxx` and the underlying implementation of hypergeometric functions. Any regression in overload resolution, declaration gating, or NaN handling will surface here.
- The repeated use of both generic `hyperg` and explicit-width wrappers `hypergf`/`hypergl` checks that the typed convenience APIs remain behaviorally aligned with the templated or overloaded base entry point.

## Risks

- The test only checks `std::isnan(result)`, not NaN payload preservation, floating-point exception flags, `errno`, or signaling-NaN behavior. An implementation could still regress in those dimensions without failing this file.
- Coverage is intentionally narrow: only one argument at a time is NaN, and all remaining operands are benign constants. Mixed exceptional inputs, infinities, denormals, or singular parameter combinations are not exercised.
- The test assumes IEEE-like NaN propagation because of `dg-add-options ieee`; targets with different floating-point behavior may rely on harness filtering rather than code-level adaptation.
- If the special-function declarations move, are renamed, or become conditionally unavailable under different feature macros, this file may fail at compile time even if the underlying implementation is correct.

## Test/Build Signals

- Build signal: successful compilation requires a C++11-capable test environment plus the `__STDCPP_WANT_MATH_SPEC_FUNCS__` feature define injected by the dg options ([check_nan.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/libstdc++-v3/testsuite/ext/special_functions/hyperg/check_nan.cc:1)).
- Environment signal: the test is skipped for strict `-std=c++*` modes because the GNU extension APIs are not expected there ([check_nan.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/libstdc++-v3/testsuite/ext/special_functions/hyperg/check_nan.cc:5)).
- Runtime pass signal: all twenty result checks across the four test functions must satisfy `std::isnan`.
- Runtime failure signal: any overload returning a non-NaN value or trapping before the assertion sequence completes causes the testsuite to report a failure through `VERIFY`.
