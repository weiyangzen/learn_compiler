# Research: sources/llvm-project/libc/src/CMakeLists.txt

## Purpose
Defines the top-level libc source directory build graph by adding functional subdirectories and gating some components by target OS or full-build mode.

## Important APIs/Data Structures
Uses `add_subdirectory` for `__support`, C library families such as `stdio`, `stdlib`, `string`, and conditionally Linux-only and full-build-only directories. It checks `LIBC_TARGET_OS`, `LIBC_COMPILER_HAS_EXT_VECTOR_TYPE`, and `LLVM_LIBC_FULL_BUILD`.

## Control Flow
CMake enters `__support` first, then common libc subdirectories. Linux-specific directories are added only for Linux targets; `mathvec` requires extended vector support; the file returns early unless full build is enabled.

## Dependencies
Depends on LLVM libc CMake functions and configuration variables established by the surrounding build system.

## Integration Points
Controls whether support libraries and higher-level libc components are visible to the build. The listed `__support/CPP` targets enter through this file.

## Risks
Changing order or gates can hide targets, create missing dependency errors, or unexpectedly expand non-full builds.

## Test/Build Signals
Build signal is CMake configuration success for full and non-full builds, Linux and non-Linux targets, and vector/non-vector compiler configurations.
