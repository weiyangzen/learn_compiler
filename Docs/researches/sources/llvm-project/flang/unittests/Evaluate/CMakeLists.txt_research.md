# Research: sources/llvm-project/flang/unittests/Evaluate/CMakeLists.txt

## Purpose
This CMake file declares Flang's non-GoogleTest unit programs for the evaluate subsystem. It groups tests for bit utilities, expression formatting, integer/logical/real value semantics, intrinsic resolution, and folding behavior.

## Important APIs/Data Structures
- `add_flang_nongtest_unittest(...)` declares each standalone test executable.
- Targets include `leading-zero-bit-count`, `bit-population-count`, `uint128`, `expression`, `integer`, `intrinsics`, `logical`, `real`, and `folding`.
- Some targets list Flang component libraries such as `FortranEvaluate`, `FortranParser`, and `FortranDecimal`.
- `LLVM_REQUIRES_EH` and `LLVM_REQUIRES_RTTI` are enabled before the `real` test.

## Control Flow
CMake sets the runtime output directory, then registers one executable per source. The file uses straightforward target declarations with library lists attached inside each macro call. The real test receives exception/RTTI settings because its dependencies require them.

## Dependencies
The build depends on Flang's CMake macros and the Evaluate, Parser, Decimal, and support libraries required by the individual programs. LLVM support libraries are pulled through the macro and component dependencies.

## Integration Points
These tests run as standalone executables in the Flang unit-test suite. They are close to the core constant-expression machinery used by semantic analysis and folding.

## Risks
Because the tests are nongtest binaries, failures are reported through `flang/Testing/testing.h` and process status, not GoogleTest discovery. Missing library entries here can surface as link-time failures after source changes add new evaluate dependencies.

## Test/Build Signals
Successful configuration creates all listed executable targets. Build success validates component linkage; passing tests validate evaluate primitives and folding behavior.
