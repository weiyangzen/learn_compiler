# Research: sources/llvm-project/libc/test/src/CMakeLists.txt

## Purpose
Top-level CMake dispatcher for libc source unit tests and helper definition for floating-point unit tests.

## Important APIs/data structures
Defines `add_fp_unittest(name)` with options for MPFR/MPC, unit-only, hermetic-only, link libraries, and dependencies; then calls many `add_subdirectory` entries.

## Control flow
The helper validates MPFR/MPC availability, sets test type, appends FP helper libraries and dependencies, and calls `add_libc_test`. The file then registers common test subdirectories, Linux-only groups, vector math when available, and full-build-only groups.

## Dependencies
Depends on CMake variables such as `LIBC_TESTS_CAN_USE_MPFR`, `LIBC_TARGET_OS`, `LIBC_COMPILER_HAS_EXT_VECTOR_TYPE`, and `LLVM_LIBC_FULL_BUILD`.

## Integration points
Centralizes how math/FP tests enter the libc unit-test graph and gates platform-specific test directories.

## Risks
Incorrect gating can silently skip major test groups; MPFR/MPC linkage rules differ by OS.

## Test/build signals
Successful configuration yields subdirectory targets and FP tests with expected dependencies and link libraries.
