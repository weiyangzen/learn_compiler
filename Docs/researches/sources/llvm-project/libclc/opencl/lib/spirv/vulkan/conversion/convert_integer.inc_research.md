# Research: sources/llvm-project/libclc/opencl/lib/spirv/vulkan/conversion/convert_integer.inc

## Purpose
Generates Vulkan integer conversion wrappers while leaving native default and `_rte` non-saturating conversions to the target.

## Important APIs/Data Structures
- Important visible symbols and knobs include macros: `__CLC_DEFINE_FUNCTION_ROUNDING_MODE_SATURATION_IMPL`, `__CLC_DEFINE_FUNCTION_ROUNDING_MODE_SATURATION`, `__CLC_DEFINE_FUNCTION_ROUNDING_MODE_IMPL`, `__CLC_DEFINE_FUNCTION_ROUNDING_MODE`.
- Core data structures are macro-selected OpenCL generic types such as `__CLC_GENTYPE`, vector-width variants, and address-space-qualified pointers.

## Control Flow
The fragment emits straight-line wrapper definitions in the current libclc macro context, with computation delegated to matching `__clc_*` implementations.

## Dependencies
- Depends on libclc macro definitions for generic type, vector width, address spaces, overload attributes, and matching internal `__clc_*` symbols or `libclc_add_sources` infrastructure.

## Integration Points
- Integrated by libclc OpenCL `.cl` sources or by CMake source registration for target-specific libclc libraries.

## Risks
Main risks are macro-context drift, wrong address-space or scalar/vector overload exposure, and mismatch between public wrapper signatures and internal `__clc_*` builtins.

## Test/Build Signals
- Successful libclc target compilation and OpenCL builtin tests that instantiate the generated overloads are the primary signal.
