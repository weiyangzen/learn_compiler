# Research: sources/llvm-project/compiler-rt/cmake/Modules/BuiltinTests.cmake

## Purpose
This module implements compile-only feature checks for compiler-rt builtins. It avoids linker dependence by constructing and executing a compile command directly from CMake's C compile rule.

## Important APIs/data structures
- Functions: `try_compile_only(output [SOURCE ...] [FLAGS ...])`, `builtin_check_c_compiler_flag(flag output)`, and `builtin_check_c_compiler_source(output source)`.
- Uses `CMAKE_C_COMPILE_OBJECT`, `CMAKE_C_COMPILER`, `CMAKE_C_FLAGS`, `CMAKE_C_COMPILER_TARGET`, and `CMAKE_BINARY_DIR/CMakeFiles` scratch files.
- Uses `CHECK_COMPILER_FLAG_COMMON_PATTERNS` from `CMakeCheckCompilerFlagCommonPatterns` to detect warning/error text.

## Control flow
- `try_compile_only` writes a simple C source or caller-provided source, substitutes CMake compile-rule placeholders, adds requested flags and Clang target flags, strips quotes, splits the command, and runs it with `execute_process`.
- It scans stdout/stderr for common unsupported-flag patterns and returns `True` only when the command exits zero and no error pattern is found.
- Failed checks append details to `CMakeError.log`.
- The two `builtin_check_*` wrappers cache results and print CMake status messages.

## Dependencies
- Depends on CMake's generated compile rule format and common compiler-flag failure regexes.
- Depends on the C compiler being able to compile the scratch file without linking.

## Integration points
- Used by compiler-rt builtins configuration to probe flags and source features during configure.
- Avoids false failures in bootstrap/cross contexts where linking is unavailable.

## Risks
- Manual placeholder substitution can break if CMake changes `CMAKE_C_COMPILE_OBJECT` format.
- Stripping quotes makes paths or flags with spaces fragile, as the comment acknowledges.
- `builtin_check_c_compiler_source` cache help references `${flag}`, which is not an argument in that function.

## Test/build signals
- Configure signal: status messages show feature tests succeeding/failing and cache variables are populated.
- Diagnostic signal: failed compile-only probes append command/output/error details to `CMakeError.log`.
