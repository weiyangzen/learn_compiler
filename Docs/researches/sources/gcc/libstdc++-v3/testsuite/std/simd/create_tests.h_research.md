# Research: sources/gcc/libstdc++-v3/testsuite/std/simd/create_tests.h

## Purpose
- This header is the SIMD testsuite instantiation helper. It drives the `Tests<simd::vec<...>>` template over a fixed scalar-type set and switches between normal and wider expensive instantiations, so the surrounding `.cc` files can focus on behavior instead of boilerplate.

## Important APIs/Data Structures
- Primary surface area includes `simd::vec`.
- Local support types or aliases include `T`, which model custom iterators, sentinels, wrappers, or helper containers needed to exercise edge conditions.

## Control Flow
- `create_tests()` is the whole control flow: it loops over a fixed scalar-type pack and instantiates `Tests<simd::vec<T>>` or the wider expensive variants depending on `EXPENSIVE_TESTS`.
- There is no runtime oracle here by itself; its job is to trigger template instantiation and registration in the surrounding SIMD translation units.

## Dependencies
- Direct header dependencies are `<stdfloat>`.

## Integration Points
- The SIMD tests integrate vector operations with the vendor implementation through the public `<simd>` header and a shared harness, which makes them useful both for API conformance and backend-sensitive regressions.
- Target gates such as x86 and `-msse2` couple these files to concrete hardware/ABI assumptions, especially for reduction, load, mask, and arithmetic behavior.

## Risks
- SIMD behavior is highly target- and ABI-sensitive; failures can stem from code generation, alignment handling, lane masking rules, or backend lowering rather than from obvious surface-API mistakes.

## Test/Build Signals
- This header is build-significant because every including SIMD test depends on it for instantiation breadth, even though it does not define a standalone `main`.
