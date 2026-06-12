# Research: sources/llvm-project/compiler-rt/cmake/Modules/CompilerRTMockLLVMCMakeConfig.cmake

## Purpose
This module provides a fallback approximation of `LLVMConfig.cmake` effects when compiler-rt is configured against an LLVM toolchain that does not ship LLVM CMake package files. Its stated use is generating compiler-rt lit test suites against arbitrary toolchains, not fully supporting all runtime builds.

## Important APIs/Data Structures
The public entry point is `compiler_rt_mock_llvm_cmake_config()`, which calls `compiler_rt_mock_llvm_cmake_config_set_cmake_path`, `compiler_rt_mock_llvm_cmake_config_set_target_triple`, and `compiler_rt_mock_llvm_cmake_config_include_cmake_files`. It sets `LLVM_CMAKE_DIR`, appends `CMAKE_MODULE_PATH`, derives `LLVM_TARGET_TRIPLE`, and includes `AddLLVM.cmake`.

## Control Flow
The macro first points `LLVM_CMAKE_DIR` at `${LLVM_MAIN_SRC_DIR}/cmake/modules` and validates it. Target triple resolution prefers `CMAKE_C_COMPILER_TARGET` when `COMPILER_RT_DEFAULT_TARGET_ONLY` is enabled, otherwise runs the compiler with `-dumpmachine` or `/clang:-dumpmachine`. It rejects empty triples or unsupported compiler IDs.

## Dependencies
It depends on a valid LLVM source tree in monorepo layout, a usable C or clang-cl compiler, and `LLVM_MAIN_SRC_DIR` being inferred by `CompilerRTUtils.cmake`. It includes LLVM's `AddLLVM.cmake` directly.

## Integration Points
`load_llvm_config` in `CompilerRTUtils.cmake` includes this module when `find_package(LLVM)` fails. Later compiler-rt CMake code relies on the mocked `LLVM_TARGET_TRIPLE` and LLVM CMake modules.

## Risks
The mocked configuration is partial. It does not reproduce all package variables, targets, or library metadata that a real LLVM install exports. Non-Clang/GNU compiler IDs fatal out during triple detection. If `${LLVM_MAIN_SRC_DIR}` points at a mismatched source tree, CMake helpers may not match the toolchain under test.

## Test/Build Signals
Expected configure messages include attempts to mock `LLVMConfig.cmake`, the chosen `LLVM_CMAKE_DIR`, and `TARGET_TRIPLE`. Failure signals are fatal errors for missing LLVM CMake modules, failed compiler triple extraction, or an empty target triple.
