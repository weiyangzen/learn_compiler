# Research: sources/llvm-project/libc/src/stdio/printf_core/linux/CMakeLists.txt

## Purpose

This CMake file declares the Linux-specific printf error-mapper header library. It selects the Linux mapping from internal printf errors to POSIX errno values.

## Important APIs/data structures

The build API is `add_header_library(error_mapper ...)` with `HDRS error_mapper.h` and dependencies on printf core structures and errno macros.

## Control flow

CMake creates a header-library target for the Linux implementation so printf wrappers can include the correct platform mapper when building for Linux.

## Dependencies

It depends on the libc CMake header-library infrastructure, `libc.src.stdio.printf_core.core_structs`, and `libc.hdr.errno_macros`.

## Integration points

This file integrates Linux errno semantics into the same public printf wrappers that use `printf_core::internal_error_to_errno()`.

## Risks

Risks are platform-selection mistakes and missing dependencies that can break standalone target builds.

## Test/build signals

Build signals are successful Linux libc configuration and printf wrapper compilation using this mapper target.
