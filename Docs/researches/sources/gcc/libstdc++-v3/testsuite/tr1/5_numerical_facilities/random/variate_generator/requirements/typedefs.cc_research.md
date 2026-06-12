# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/random/variate_generator/requirements/typedefs.cc

_Specification anchor in source: 5.1.3 class template variate_generator_

## Purpose
This file is a compile-only type-relationship test for `std::tr1::variate_generator`. It checks the published nested typedefs for the value, reference, and pointer forms of the engine template parameter.

## Important APIs/Data Structures
- `std::tr1::variate_generator<E, D>`, `std::tr1::variate_generator<E&, D>`, and `std::tr1::variate_generator<E*, D>` are each instantiated as separate cases.
- `require_same<T, U>` is used as a compile-time equality probe for `engine_type`, `engine_value_type`, `distribution_type`, and `result_type`.
- `E` is a `linear_congruential` engine alias and `D` is a `uniform_int<int>` distribution alias.

## Control Flow
- `test01`, `test02`, and `test03` each alias one `variate_generator` form as `test_type`.
- Within each function, the nested typedefs are extracted and matched against the expected types through `require_same` declarations.
- There is no runtime execution path; a mismatch manifests as an incomplete-type compile error.

## Dependencies
- Depends on `<tr1/random>` for both the `variate_generator` template and the engine/distribution aliases used in the checks.
- Does not rely on testsuite runtime helpers because the type-equality mechanism is encoded in the source itself.

## Integration Points
- Checks the exact API surface generic callers depend on when storing engines by value, reference, or pointer.
- Separates typedef verification from the constructor/callability regression covered by `37986.cc`.

## Risks
- It does not test generation semantics or lifetime issues that can arise when the engine is referenced indirectly.
- If the typedefs are right but `operator()` or constructor forwarding is broken, this file will still compile.

## Test/Build Signals
- Contains `dg-do compile`, so compile-time type validation is the only success criterion.
- The intentionally undefined primary template `require_same` turns type mismatches into hard compile failures.
