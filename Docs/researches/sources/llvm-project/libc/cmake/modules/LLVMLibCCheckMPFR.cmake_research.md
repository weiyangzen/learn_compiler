# Research: sources/llvm-project/libc/cmake/modules/LLVMLibCCheckMPFR.cmake

## Purpose
This module determines whether libc tests can use the MPFR library for high-precision reference checks.

## Important APIs/Data Structures
It reads `LLVM_LIBC_MPFR_INSTALL_PATH`, `LIBC_TARGET_OS_IS_GPU`, and `LLVM_LIBC_FULL_BUILD`, and sets `LIBC_TESTS_CAN_USE_MPFR`.

## Control Flow
An explicit MPFR install path enables MPFR use. GPU and full-build modes disable it. Otherwise the module try-compiles `utils/MPFRWrapper/check_mpfr.cpp` and links against `-lmpfr -lgmp -latomic`.

## Dependencies
It depends on the MPFR wrapper check source, MPFR/GMP system libraries, `try_compile`, and libc compile options.

## Integration Points
The top-level libc CMake includes this before MPC detection, and math tests use the resulting variable to decide whether MPFR-backed checks are available.

## Risks
Providing an install path bypasses the compile/link probe in this module. Full-build and GPU modes disable MPFR because the external library cannot currently be built by libc's own facilities.

## Test/Build Signals
The `LIBC_TESTS_CAN_USE_MPFR` CMake variable is the primary signal for downstream test enablement.
