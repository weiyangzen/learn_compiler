# Research: sources/llvm-project/libclc/opencl/lib/generic/shared/vstore.inc

## Purpose
Generates OpenCL `vstoreN`, `vstore_halfN`, and `vstorea_halfN` wrappers across supported address spaces and half rounding modes.

## Important APIs/Data Structures
- Important visible symbols and knobs include macros: `__CLC_VSTORE_TY`, `__CLC_VSTORE_NAME`, `__CLC_VSTORE_HALF_NAME`, `__CLC_VSTOREA_HALF_NAME`, `__CLC_VSTORE_DEF`, `__CLC_VSTORE_HALF_DEF`, `__CLC_VSTORE_HALF_DEF_ALL_MODES`.
- Core data structures are macro-selected OpenCL generic types such as `__CLC_GENTYPE`, vector-width variants, and address-space-qualified pointers.

## Control Flow
The fragment is included under an existing macro context. Preprocessor gates such as `#ifndef __CLC_SCALAR`, `#if _CLC_DISTINCT_GENERIC_AS_SUPPORTED`, `#ifdef __CLC_FPSIZE`, `#if __CLC_FPSIZE == 32 || __CLC_FPSIZE == 64`, `#if _CLC_DISTINCT_GENERIC_AS_SUPPORTED` select which wrappers are emitted, and the wrappers forward directly to matching internal symbols.

## Dependencies
- Depends on libclc macro definitions for generic type, vector width, address spaces, overload attributes, and matching internal `__clc_*` symbols or `libclc_add_sources` infrastructure.

## Integration Points
- Integrated by libclc OpenCL `.cl` sources or by CMake source registration for target-specific libclc libraries.

## Risks
Main risks are macro-context drift, wrong address-space or scalar/vector overload exposure, and mismatch between public wrapper signatures and internal `__clc_*` builtins.

## Test/Build Signals
- Successful libclc target compilation and OpenCL builtin tests that instantiate the generated overloads are the primary signal.
