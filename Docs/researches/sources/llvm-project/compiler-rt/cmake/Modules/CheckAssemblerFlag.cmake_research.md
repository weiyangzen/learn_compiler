# Research: sources/llvm-project/compiler-rt/cmake/Modules/CheckAssemblerFlag.cmake

## Purpose
This module defines a helper to test whether the assembler accepts a specific command-line flag. It fills a gap because CMake's standard compiler-flag checks do not directly cover ASM in the needed way.

## Important APIs/data structures
- Function: `check_assembler_flag(outvar flag)`.
- Uses `CMAKE_TRY_COMPILE_TARGET_TYPE=STATIC_LIBRARY`, a scratch `CheckAssemblerFlag.S`, and `try_compile`.
- Passes `-DCMAKE_ASM_COMPILER_TARGET=${CMAKE_C_COMPILER_TARGET}` into the try-compile.

## Control flow
- If `outvar` is already defined, the function does nothing.
- Otherwise it emits a `message(CHECK_START ...)` unless quiet mode is enabled.
- It writes an empty assembly source and calls `try_compile` with the requested flag as a compile definition.
- It emits `CHECK_PASS` or `CHECK_FAIL` based on the result.

## Dependencies
- Depends on CMake's ASM language support and try-compile infrastructure.
- Depends on a C compiler target value when cross-targeting assembly.

## Integration points
- Used by compiler-rt configuration to gate assembler flags before adding them to runtime builds.
- Static-library try-compile avoids requiring a working linker or entry symbol.

## Risks
- Empty assembly may not exercise flags that only fail with real instructions.
- Passing the flag through `COMPILE_DEFINITIONS` relies on CMake treating it as a compile option in try-compile context.
- Cached `outvar` values can hide changes in compiler/toolchain flags between configure runs.

## Test/build signals
- Configure signal: CMake check output reports whether the assembler accepted the flag.
- Build signal: assembler flags accepted by this helper do not fail when compiling compiler-rt assembly sources.
