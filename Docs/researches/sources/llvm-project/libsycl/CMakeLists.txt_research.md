# Research: sources/llvm-project/libsycl/CMakeLists.txt

## Purpose
Top-level CMake configuration for the libsycl subproject.

## Important APIs/Data Structures
Defines project paths, C++17 requirements, build options `LIBSYCL_ENABLE_WERROR` and `LIBSYCL_ENABLE_PEDANTIC`, ABI/version variables, generated header configuration, header-copy targets, install rules, runtime library names, and the `libsycl-toolchain` aggregate target.

## Control Flow
CMake validates platform constraints, computes output/install directories, configures `version.hpp`, copies and installs public headers, names the shared runtime, adds `src`, `tools`, and optionally `test`, then creates the all target.

## Dependencies
Part of the listed libsycl slice; it integrates through the public headers, CMake targets, or the shown implementation wrappers rather than standalone execution.

## Integration Points
For libsycl, this file connects to neighboring declarations/definitions through the object-wrapper and build-system contracts visible in the listed files.

## Risks
This file controls every libsycl build. Output-directory, ABI namespace, generated-header, or install-rule mistakes can break packaging even when sources compile.

## Test/Build Signals
CMake configure/build signals include fatal Windows compiler/CRT checks, successful `sycl-headers`, `libsycl-runtime-libraries`, and `libsycl-toolchain` targets.
