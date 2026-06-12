# Research: sources/llvm-project/libsycl/src/CMakeLists.txt

## Purpose
Builds and installs the libsycl runtime shared library.

## Important APIs/Data Structures
Defines `add_sycl_rt_library`, object/shared library targets, compile definitions/options, include directories, linker script/PDB handling, thread and LLVM library links, version/output properties, `LIBSYCL_SOURCES`, and install rules.

## Control Flow
CMake compiles runtime sources into an object library, wraps them in a shared library, wires dependencies on generated headers and LLVM offload/object support, applies platform-specific flags, links dependencies, and installs the result.

## Dependencies
Part of the listed libsycl slice; it integrates through the public headers, CMake targets, or the shown implementation wrappers rather than standalone execution.

## Integration Points
For libsycl, this file connects to neighboring declarations/definitions through the object-wrapper and build-system contracts visible in the listed files.

## Risks
Source-list omissions, visibility/linker-script mistakes, or dependency/include path drift break runtime linkage. Windows and Unix branches have different failure modes.

## Test/Build Signals
Build signals are successful `sycl_object` compilation and `${LIBSYCL_LIB_NAME}` shared-library link/install.
