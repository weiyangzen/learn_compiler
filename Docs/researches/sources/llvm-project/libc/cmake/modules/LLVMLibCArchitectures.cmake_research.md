# Research: sources/llvm-project/libc/cmake/modules/LLVMLibCArchitectures.cmake

## Purpose
This module detects the libc target architecture and operating system from compiler or explicit target triples and establishes target-specific CMake booleans/options.

## Important APIs/Data Structures
The main helper is `get_arch_and_system_from_triple(triple arch_var sys_var)`. Outputs include `LIBC_TARGET_ARCHITECTURE`, `LIBC_TARGET_OS`, `LIBC_CROSSBUILD`, architecture booleans such as `LIBC_TARGET_ARCHITECTURE_IS_X86_64`, and OS booleans such as `LIBC_TARGET_OS_IS_LINUX` or `LIBC_TARGET_OS_IS_GPU`.

## Control Flow
For MSVC it assumes a host build. Otherwise it queries the compiler target triple, checks incompatible triple variables, derives an explicit target when provided, parses architecture/system, adds `--target` for Clang cross-builds, normalizes baremetal/Linux/freebsd/GPU OS names, sets architecture/OS booleans, adds macOS SDK includes when needed, rejects unsupported full-build Windows mode, and prints the final platform.

## Dependencies
It depends on CMake compiler variables, `execute_process()` compiler introspection, LLVM runtime target variables, target triple strings, and libc compile-option variables.

## Integration Points
The top-level libc CMake includes this early so all later config, feature detection, compile rules, and subdirectory logic can branch on target architecture and OS.

## Risks
Triple parsing is string-based and only recognizes listed architecture/system patterns. GCC cross-builds with mismatched triples are fatal because GCC lacks a Clang-style `--target` option. The file appends `--target` in two places when explicit triples differ, so duplicate options are possible.

## Test/Build Signals
CMake status output `Building libc for ... on ...` with compile options confirms the detected target and cross-build behavior.
