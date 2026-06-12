# Research: sources/llvm-project/libc/cmake/modules/LLVMLibCCheckMPC.cmake

## Purpose
This module determines whether libc tests can use the MPC library, but only after MPFR support is available.

## Important APIs/Data Structures
It reads `LIBC_TESTS_CAN_USE_MPFR`, `LIBC_MPC_INSTALL_PATH`, `LIBC_TARGET_OS_IS_GPU`, and `LLVM_LIBC_FULL_BUILD`, and sets `LIBC_TESTS_CAN_USE_MPC`.

## Control Flow
If MPFR is unavailable the module does nothing. If an MPC install path is provided it enables MPC tests. GPU and full-build modes disable MPC. Otherwise it try-compiles `utils/MPCWrapper/check_mpc.cpp` and links against `-lmpc -lmpfr -lgmp -latomic`.

## Dependencies
It depends on the MPC wrapper check source, MPFR/GMP/MPC system libraries, `try_compile`, and libc compile options.

## Integration Points
The top-level libc CMake includes it so math tests can conditionally use high-precision MPC reference checks.

## Risks
The module treats an install path as sufficient without validating headers/libs here. Full-build and GPU modes intentionally disable MPC because building that external library with libc's facilities is not supported.

## Test/Build Signals
The value of `LIBC_TESTS_CAN_USE_MPC` in the CMake cache/configure output determines whether MPC-backed tests can be enabled.
