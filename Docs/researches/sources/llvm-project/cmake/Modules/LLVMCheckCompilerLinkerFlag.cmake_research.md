# Research: sources/llvm-project/cmake/Modules/LLVMCheckCompilerLinkerFlag.cmake

## Purpose
This module defines a helper for checking compiler flags that must also be present at link time. It wraps CMake's compiler-flag check with temporary `CMAKE_REQUIRED_FLAGS` state.

## Important APIs/data structures
- Function: `llvm_check_compiler_linker_flag(lang flag out_var)`.
- Includes `CMakePushCheckState` and `CheckCompilerFlag`.
- Uses `cmake_push_check_state` and `cmake_pop_check_state`.

## Control flow
- Pushes CMake check state.
- Appends the requested flag to `CMAKE_REQUIRED_FLAGS`, making it apply to both compile and link phases of the test.
- Calls `check_compiler_flag(lang "" out_var)`.
- Pops state to restore previous check variables.

## Dependencies
- Depends on CMake modules `CMakePushCheckState` and `CheckCompilerFlag`.
- Depends on CMake's convention that `CMAKE_REQUIRED_FLAGS` affects both compilation and linking in checks.

## Integration points
- Used where a flag is only valid if it can be used consistently for compile and link commands.
- Prevents false negatives from CMake's normal compiler-only flag checks when the flag is needed for linker success.

## Risks
- Passing an empty flag to `check_compiler_flag` means the actual candidate is only in `CMAKE_REQUIRED_FLAGS`; this pattern depends on CMake behavior.
- Flags containing complex quoting or semicolon lists may need careful caller handling.
- The helper tests the configured environment, not every target-specific flag combination.

## Test/build signals
- Configure signal: `out_var` is set consistently for flags needed during both compile and link checks.
- Build signal: targets using accepted flags do not later fail because the link step lacked the same flag.
