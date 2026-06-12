# Research: sources/llvm-project/libclc/opencl/lib/spirv/vulkan/conversion/convert_float.inc

## Purpose
Generates Vulkan floating conversion wrappers for float-to-float, integer-to-float, and float-to-integer conversion families.

## Important APIs/Data Structures
- Important visible symbols and knobs include macros: `__CLC_DEFINE_FUNCTION_ROUNDING_MODE`.
- Core data structures are macro-selected OpenCL generic types such as `__CLC_GENTYPE`, vector-width variants, and address-space-qualified pointers.

## Control Flow
The fragment is included under an existing macro context. Preprocessor gates such as `#ifdef __CLC_F2F`, `#elif defined(__CLC_I2F)`, `#elif defined(__CLC_F2I)`, `#ifdef __CLC_HAVE_RTE` select which wrappers are emitted, and the wrappers forward directly to matching internal symbols.

## Dependencies
- Depends on libclc macro definitions for generic type, vector width, address spaces, overload attributes, and matching internal `__clc_*` symbols or `libclc_add_sources` infrastructure.

## Integration Points
- Integrated by libclc OpenCL `.cl` sources or by CMake source registration for target-specific libclc libraries.

## Risks
Main risks are macro-context drift, wrong address-space or scalar/vector overload exposure, and mismatch between public wrapper signatures and internal `__clc_*` builtins.

## Test/Build Signals
- Successful libclc target compilation and OpenCL builtin tests that instantiate the generated overloads are the primary signal.
