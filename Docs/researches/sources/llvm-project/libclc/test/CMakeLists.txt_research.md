# Research: sources/llvm-project/libclc/test/CMakeLists.txt

## Purpose
Configures the libclc lit site file and defines the `check-libclc` test target.

## Important APIs/Data Structures
- Important visible symbols and knobs include cache/config variables: `LLVM_TOOLS_DIR`, `LIBCLC_TARGET_CPU`; build/test commands: `configure_lit_site_cfg`, `add_lit_testsuite`.

## Control Flow
CMake evaluates the file top to bottom: cache variables and helper functions are defined first, then later statements register sources, configure tests, or add subdirectories.

## Dependencies
- Depends on LLVM lit, clang/tool substitutions, configured libclc build variables, and target feature data from the surrounding test harness.

## Integration Points
- Integrated by the libclc CMake/lit pipeline and the `check-libclc` target.

## Risks
Main risks are stale target-feature names, missing LLVM tools, and substitutions that do not match the configured target triple or CPU.

## Test/Build Signals
- Run or configure `check-libclc`; valid signals are correct lit discovery, target features, substitutions, and FileCheck update behavior.
