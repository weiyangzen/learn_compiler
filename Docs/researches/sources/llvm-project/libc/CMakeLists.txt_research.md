# Research: sources/llvm-project/libc/CMakeLists.txt

## Purpose
This is the top-level CMake entry point for the LLVM libc runtime subproject. It configures namespace, target platform, compile/link options, JSON config loading, entrypoint/header lists, optional linting/docs/tests, and subdirectory layout.

## Important APIs/Data Structures
Important CMake variables and options include `LIBC_NAMESPACE`, `LIBC_TARGET_TRIPLE`, `LLVM_LIBC_FULL_BUILD`, `LLVM_LIBC_ENABLE_LINTING`, `LLVM_LIBC_ALL_HEADERS`, `LLVM_LIBC_ENABLE_EXPERIMENTAL_ENTRYPOINTS`, `LIBC_CONFIG_PATH`, `LIBC_KERNEL_HEADERS`, `LIBC_ENABLE_UNITTESTS`, `LIBC_ENABLE_HERMETIC_TESTS`, and `LIBC_INCLUDE_DOCS`.

## Control Flow
Configuration rejects builds rooted directly in `libc`, resets inherited include/definition state, discovers compiler resource paths, includes architecture/config/check modules, loads global and target JSON config files, computes include/library install locations, handles GPU/baremetal unit-test policy, loads entrypoint/header/exclude files, removes excluded entrypoints, and adds implementation, test, benchmark, startup, and docs subdirectories.

## Dependencies
It depends on LLVM common CMake policy modules, libc CMake modules such as `LLVMLibCArchitectures`, `LibcConfig`, `LLVMLibCCheckMPFR`, `LLVMLibCCheckMPC`, `LLVMLibCCheckCpuFeatures`, `CheckCompilerFeatures`, and `LLVMLibCRules`, plus target config files under `config/`.

## Integration Points
All libc libraries, headers, tests, fuzzers, benchmarks, and docs are configured beneath this file, so downstream CMake modules consume the variables and target lists it establishes.

## Risks
Platform config discovery is fatal if target configs or entrypoint lists are missing. Cross-builds rely on compiler resource-dir probing and architecture detection. Linting requires matching clang and clang-tidy major versions. Full builds deliberately alter include search paths and disable unit tests for GPU/baremetal.

## Test/Build Signals
Successful CMake configuration prints the namespace, compiler resource directory, config options, CPU/compiler feature checks, and target platform. Build signals include generated config docs, selected entrypoints, and successful subdirectory generation.
