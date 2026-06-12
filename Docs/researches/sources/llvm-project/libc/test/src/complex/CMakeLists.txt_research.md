# Research: sources/llvm-project/libc/test/src/complex/CMakeLists.txt

## Purpose
Registers libc complex-number floating-point unit tests for conjugate, projection, real-part, and imaginary-part functions across supported precisions.

## Important APIs/Data Structures
Uses `add_custom_target(libc-complex-unittests)` and many `add_fp_unittest` calls. Test families include `conj*`, `cproj*`, `creal*`, and `cimag*`, with variants for float, double, long double, `_Float16`, and `_Float128`.

## Control Flow
Each block declares a test source and dependency on the matching libc complex implementation. `cprojf_test` is marked `NEED_MPC`.

## Dependencies
Depends on corresponding `libc.src.complex.*` targets for every registered function.

## Integration Points
Connects public complex math APIs to the floating-point unit-test infrastructure and shared template fixtures.

## Risks
Precision availability varies by target; unsupported `_Float16` or `_Float128` paths must be gated by the broader build system. MPC availability gates at least one projection test.

## Test/Build Signals
CMake should produce complex test targets for every supported variant and link each against its matching implementation.
