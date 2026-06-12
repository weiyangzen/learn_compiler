# Research: sources/llvm-project/libclc/opencl/lib/spirv/vulkan/shared/vstore_half.inc

## Purpose
Generates Vulkan-specific fp32 `vstore_half` and `vstorea_half` forms for scalar/vector data and supported address spaces.

## Important APIs/Data Structures
- The important surface is the declarations or configuration effects produced when the file is included or loaded.
- Core data structures are macro-selected OpenCL generic types such as `__CLC_GENTYPE`, vector-width variants, and address-space-qualified pointers.

## Control Flow
The fragment is included under an existing macro context. Preprocessor gates such as `#if __CLC_FPSIZE == 32`, `#ifndef __CLC_SCALAR`, `#if _CLC_DISTINCT_GENERIC_AS_SUPPORTED`, `#if _CLC_DISTINCT_GENERIC_AS_SUPPORTED` select which wrappers are emitted, and the wrappers forward directly to matching internal symbols.

## Dependencies
- Depends on libclc macro definitions for generic type, vector width, address spaces, overload attributes, and matching internal `__clc_*` symbols or `libclc_add_sources` infrastructure.

## Integration Points
- Integrated by libclc OpenCL `.cl` sources or by CMake source registration for target-specific libclc libraries.

## Risks
Main risks are macro-context drift, wrong address-space or scalar/vector overload exposure, and mismatch between public wrapper signatures and internal `__clc_*` builtins.

## Test/Build Signals
- Successful libclc target compilation and OpenCL builtin tests that instantiate the generated overloads are the primary signal.
