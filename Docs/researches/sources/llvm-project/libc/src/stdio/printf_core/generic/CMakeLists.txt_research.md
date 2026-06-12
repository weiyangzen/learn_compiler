# Research: sources/llvm-project/libc/src/stdio/printf_core/generic/CMakeLists.txt

## Purpose

This CMake file declares the generic printf error-mapper header library. It wires the generic mapper into libc build graphs for targets that do not use the Linux-specific mapping.

## Important APIs/data structures

The relevant build API is `add_header_library(error_mapper ...)` with `HDRS error_mapper.h` and dependencies on printf core structures and errno macros.

## Control flow

During configuration, CMake creates a header-only target named `error_mapper` in the generic printf-core directory. Consumers can depend on it to include the generic `internal_error_to_errno()` implementation.

## Dependencies

It depends on the libc CMake helper `add_header_library`, `libc.src.stdio.printf_core.core_structs`, and `libc.hdr.errno_macros`.

## Integration points

This file integrates the generic `error_mapper.h` into platform selection for printf wrappers such as `snprintf`, `sprintf`, and `vasprintf` that translate internal errors into `libc_errno`.

## Risks

Risks are build-graph drift and dependency omissions: if errno macros or core structs are not listed, isolated header-library builds can fail even if monolithic builds happen to pass.

## Test/build signals

Build signals are successful CMake configuration and compilation of printf entrypoints using the generic mapper target.
