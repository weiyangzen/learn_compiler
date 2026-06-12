# Research: sources/llvm-project/libc/include/CMakeLists.txt

## Purpose
This CMake file drives generation and installation of llvm-libc public include headers from YAML manifests and templates.

## Important APIs/Data Structures
Important CMake entry points and targets include `llvm_libc_common_h`, `ctype`, `dirent`, `fcntl`, `dlfcn`, `endian`, `features`, `fenv`, `stdint`, `inttypes`, `float`, `limits`.

## Control Flow
It includes `LLVMLibCHeaderRules`, adds macro/type subdirectories, defines `add_header_macro`, creates generated-header targets from YAML files, and records dependencies on common headers, macro bundles, and type definitions.

## Dependencies
Referenced llvm-libc dependency targets include none declared directly.

## Integration Points
This file is part of llvm-libc's build graph; downstream generated headers or fuzzer executables depend on the targets declared here.

## Risks
YAML, template, and dependency targets must remain aligned. Missing directory creation for nested headers or incorrect resource-directory handling can break install layouts.

## Test/Build Signals
CMake configure success, target generation, and successful builds of the named header/fuzzer targets are the primary signals. For fuzzer files, successful sanitizer/libFuzzer linkage is also significant.
