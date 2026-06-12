# Research: sources/llvm-project/flang/CMakeLists.txt

## Purpose
This top-level CMake file configures the Flang subproject. It handles standalone versus monorepo builds, dependency discovery, compiler options, version/config header generation, subdirectory inclusion, test/tool/doc options, install targets, and Fortran binding header placement.

## Important APIs/data structures
Key CMake variables include `FLANG_SOURCE_DIR`, `FLANG_BINARY_DIR`, `FLANG_STANDALONE_BUILD`, `FLANG_INCLUDE_TESTS`, `FLANG_GTEST_AVAIL`, `FLANG_TOOLS_INSTALL_DIR`, `FLANG_INTRINSIC_MODULES_DIR`, `FLANG_INCLUDE_DIR`, `FLANG_VERSION*`, `FLANG_VENDOR`, `FLANG_REPOSITORY_STRING`, and `FLANG_PARALLEL_COMPILE_JOBS`. Important included modules are `AddLLVM`, `AddClang`, `AddMLIR`, `AddFlang`, `FlangCommon`, and `GetClangResourceDir`.

## Control flow
The file first enforces CMake, C++17, no in-source builds, no LLVM exception builds, Python availability, and no 32-bit CPU support. It branches for standalone builds to find LLVM, Clang, MLIR, zlib, lit, and gtest, while monorepo builds inherit LLVM/MLIR context. It then configures include paths, default options, version headers, compiler warning flags, Darwin linker metadata, job pools, subdirectories, aggregate install targets, and ISO Fortran binding header copies/installs.

## Dependencies
The script depends on LLVM common CMake utilities, LLVM/Clang/MLIR packages or monorepo targets, Python 3.8 or newer, GNU install dirs, gtest for unit tests, and platform-specific helpers such as compiler-rt discovery on clang-cl/MSVC.

## Integration points
This file is the root build integration point for Flang inside LLVM. It exposes Flang build options, wires Flang libraries/tools/tests/docs into the global build, configures headers consumed by source code, and creates install targets used by packaging.

## Risks
Standalone and monorepo paths can diverge. CMake module path ordering, LLVM/Clang/MLIR directory resolution, warning flag probing, and install component logic are all sensitive to host and build layout. The file intentionally does not build Flang-RT in standalone mode, which can surprise users expecting a complete toolchain.

## Test/build signals
Successful CMake configuration should report the Flang version, configure generated headers, and add expected subdirectories and targets. Build failures here typically show up as missing LLVM/Clang/MLIR packages, unsupported host settings, unavailable gtest, or install/export target issues.
