# Research: sources/llvm-project/flang/cmake/modules/FlangCommon.cmake

## Purpose
This file holds CMake checks shared by the Flang compiler and runtime for 128-bit floating-point support, quadmath discovery, and related compile definitions.

## Important APIs/Data Structures
Important CMake commands, targets, and generated variables include:
- `include`
- `set`
- `REAL`
- `if`
- `add_compile_definitions`
- `endif`
- `check_c_source_compiles`
- `separate_arguments`
- `execute_process`
- `file`
- `foreach`
- `string`

## Control Flow
CMake evaluates this file during Flang configuration. It expands variables, adds subdirectories or targets, configures generated files, and conditionally installs targets according to LLVM build options.

## Dependencies
The file depends on CMake itself plus LLVM/Flang CMake helpers and generated dependencies named in the source:
- `the surrounding Flang/LLVM CMake build`

## Integration Points
Integration is through the enclosing Flang CMake build: target registration, generated package files, example modules, or include-subdirectory traversal become visible to LLVM's normal configure/build/install flow.

## Risks
The quadmath and long-double probes are platform-sensitive; mismatched `FLANG_RUNTIME_F128_MATH_LIB` between compiler and runtime builds can cause link failures or wrong REAL(16) runtime behavior.

## Test/Build Signals
Build signals are a successful CMake configure, presence of expected generated files or example plugin targets, and no missing-target errors during `ninja`/`cmake --build`.
