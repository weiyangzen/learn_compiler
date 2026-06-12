# Research: sources/llvm-project/compiler-rt/unittests/CMakeLists.txt

## Purpose
Configures common lit site data for compiler-rt unit tests.

## Important APIs/Data Structures
Uses `include(AddLLVM)` and `configure_compiler_rt_lit_site_cfg`.

## Control Flow
CMake imports LLVM helper macros and generates `lit.common.unit.configured` in the binary directory from the source template.

## Dependencies
Depends on LLVM CMake modules and compiler-rt lit configuration helpers.

## Integration Points
Provides shared lit configuration consumed by compiler-rt GoogleTest unit suites.

## Risks
It defines no test binaries itself; failure is likely configure-time if the macro or template path is unavailable.

## Test/Build Signals
Build signal is successful generation of the configured lit file.
