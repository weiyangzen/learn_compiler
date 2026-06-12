# Research: sources/llvm-project/libclc/opencl/lib/generic/relational/relational_binary_def.inc

## Purpose
Provides the reusable binary relational wrapper template that maps a public relational function to a `__clc_*` implementation.

## Important APIs/Data Structures
- Important visible symbols and knobs include macros: `__CLC_IMPL_FUNCTION`, `__CLC_RETTYPE`.
- Core data structures are macro-selected OpenCL generic types such as `__CLC_GENTYPE`, vector-width variants, and address-space-qualified pointers.

## Control Flow
The fragment is included under an existing macro context. Preprocessor gates such as `#if __CLC_VECSIZE_OR_1 == 1` select which wrappers are emitted, and the wrappers forward directly to matching internal symbols.

## Dependencies
- Direct includes: `clc/utils.h`.
- Depends on libclc macro definitions for generic type, vector width, address spaces, overload attributes, and matching internal `__clc_*` symbols or `libclc_add_sources` infrastructure.

## Integration Points
- Integrated by libclc OpenCL `.cl` sources or by CMake source registration for target-specific libclc libraries.

## Risks
Main risks are macro-context drift, wrong address-space or scalar/vector overload exposure, and mismatch between public wrapper signatures and internal `__clc_*` builtins.

## Test/Build Signals
- Successful libclc target compilation and OpenCL builtin tests that instantiate the generated overloads are the primary signal.
