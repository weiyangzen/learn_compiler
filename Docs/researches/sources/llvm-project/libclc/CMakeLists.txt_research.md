# Research: sources/llvm-project/libclc/CMakeLists.txt

## Purpose
Top-level libclc CMake build definition for configuring target triples, address spaces, tools, compile flags, and aggregate libclc targets.

## Important APIs/Data Structures
- CMake commands: `cmake_minimum_required`, `if`, `project`, `endif`, `set`, `list`, `enable_language`, `include`, `option`, `message`, plus 15 more.
- CMake variables: `LLVM_SUBPROJECT_TITLE`, `CMAKE_CXX_STANDARD`, `LIBCLC_SOURCE_DIR`, `LIBCLC_ARCHS_NVPTX`, `LIBCLC_ARCHS_AMDGPU`, `LIBCLC_ARCHS_SPIRV`, `LIBCLC_ARCHS_ALL`, `LIBCLC_TARGET`, `LIBCLC_STANDALONE_BUILD`, `LIBCLC_OUTPUT_LIBRARY_DIR`, plus 14 more.

## Control Flow
CMake sets project variables, discovers LLVM tools, selects architecture-specific address spaces and compile options, defines common flags/definitions, creates aggregate targets, and wires OpenCL/C targets through included CMake modules and subdirectories.

## Dependencies
- CMake-level dependencies and variables: `LLVM_SUBPROJECT_TITLE`, `CMAKE_CXX_STANDARD`, `LIBCLC_SOURCE_DIR`, `LIBCLC_ARCHS_NVPTX`, `LIBCLC_ARCHS_AMDGPU`, `LIBCLC_ARCHS_SPIRV`, `LIBCLC_ARCHS_ALL`, `LIBCLC_TARGET`, `LIBCLC_STANDALONE_BUILD`, `LIBCLC_OUTPUT_LIBRARY_DIR`, `LIBCLC_INSTALL_DIR`, `PACKAGE_VERSION`, plus 12 more.

## Integration Points
- Integrates with the libclc OpenCL header tree and the CMake-driven builtins build; public declarations are consumed by OpenCL C compilation for target devices.

## Risks
Target triple and address-space conditionals are central correctness points; mismatches can produce bitcode for the wrong memory model. Tool discovery for `opt` and `llvm-link` is required for builtins assembly.

## Test/Build Signals
- Signals include configuring libclc CMake targets and compiling OpenCL builtins/headers for the supported target triples. Header changes should be checked by compiling consumers that include the relevant `clc/...` header.
