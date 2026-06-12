# Research: sources/gcc/libstdc++-v3/testsuite/tr1/3_function_objects/reference_wrapper/typedefs.cc

## Purpose
Runtime and compile-time contract test for the nested typedefs and legacy base-class compatibility exposed by `std::tr1::reference_wrapper`. It checks `result_type` discovery and convertibility to `std::unary_function`/`std::binary_function` where TR1 requires it.

## Important APIs/Data Structures
`std::tr1::reference_wrapper`, `std::tr1::is_same`, `std::tr1::is_convertible`, and the deprecated standard adaptors `std::unary_function` and `std::binary_function` are central. Local helper types model callables with direct `result_type` typedefs and inherited adaptor typedefs.

## Control Flow
`test01()` runs a dense series of `VERIFY` checks over wrapped function objects, function types, function pointers, and member-function pointers. The assertions confirm both the selected `result_type` and the expected base-class convertibility for unary and binary callable shapes.

## Dependencies
This file includes `<tr1/functional>`, `<tr1/type_traits>`, `<testsuite_hooks.h>`, `<testsuite_tr1.h>`. Shared test harness pieces such as `VERIFY` come from the testsuite headers when they are included.

## Integration Points
This file binds the TR1 reference-wrapper implementation to the older function-object adaptor ecosystem, which matters for backward-compatible generic code.

## Risks
The checks are specific to TR1-era adaptor requirements and will not cover modern callable conventions beyond that compatibility surface. A warning-suppression directive is needed because the legacy adaptor bases are deprecated.

## Test/Build Signals
Test/build signal: runtime test with `test01`, `main`, `test01`. Detected `VERIFY` assertions: 24. DejaGNU directives: // { dg-options "-Wno-deprecated-declarations" }.
