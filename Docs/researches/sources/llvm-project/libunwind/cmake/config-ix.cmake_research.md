# Research: sources/llvm-project/libunwind/cmake/config-ix.cmake

## Purpose
This CMake module probes platform, compiler, linker, library, and symbol capabilities needed by libunwind configuration.

## Important APIs/Data Structures
It sets feature variables such as `CXX_SUPPORTS_UNWINDLIB_EQ_NONE_FLAG`, `LIBUNWIND_HAS_C_LIB`, `LIBUNWIND_HAS_GCC_S_LIB`, `C_SUPPORTS_COMMENT_LIB_PRAGMA`, `CXX_SUPPORTS_NOSTDINCXX_FLAG`, `LIBUNWIND_USES_ARM_EHABI`, `LIBUNWIND_HAS_DL_LIB`, `LIBUNWIND_HAS_PTHREAD_LIB`, and Haiku-specific BSD/root library variables.

## Control Flow
The module checks linker flag support, C library availability, GCC support libraries unless compiler-rt is requested, sanitizer-safe required flags, pragma support for Clang, compiler flags, ARM EHABI symbols, and platform libraries.

## Dependencies
It includes CMake push/check modules, compiler flag checks, library checks, LLVM linker flag checks, symbol checks, and C source compile checks.

## Integration Points
`libunwind/CMakeLists.txt` consumes the variables to choose link flags, compile definitions, and libraries. `src/CMakeLists.txt` uses library feature variables for `dl`, `pthread`, root, and BSD link decisions.

## Risks
Feature checks can be distorted by sanitizer or cross-compilation settings, which this file partially mitigates. ARM EHABI detection must stay aligned with header preprocessor logic in `__libunwind_config.h`.

## Test/Build Signals
CMake configure logs and generated cache variables are the key signals. Build failures around missing `dl`, pthread, GCC support, or unwind tables often point back to these probes.
