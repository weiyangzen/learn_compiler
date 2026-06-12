# Research: sources/llvm-project/libc/benchmarks/gpu/src/math/platform.h

## Purpose
This header supplies GPU math platform glue for vendor-library comparisons, especially AMDGPU OCML control globals and vendor function declarations.

## Important APIs/Data Structures
For AMDGPU it defines `__oclc_*` control constants and ODR-linkage aliases. It forward-declares OCML functions such as `__ocml_exp_f64`, `__ocml_log_f32`, and `__ocml_sin_f16` when `AMDGPU_MATH_FOUND`, and NV libdevice functions such as `__nv_exp`, `__nv_logf`, and `__nv_sin` when `NVPTX_MATH_FOUND`.

## Control Flow
Benchmark sources include this header only when CMake sets a vendor math macro. The declarations let benchmark source call linked vendor bitcode functions directly, while AMD control symbols satisfy OCML codegen/runtime expectations.

## Dependencies
It depends on libc stdint proxy, macro attributes/config/type-property headers, target architecture macros, and CMake-provided `AMDGPU_MATH_FOUND` or `NVPTX_MATH_FOUND` definitions.

## Integration Points
The header bridges GPU math benchmark sources with external ROCm OCML or CUDA libdevice bitcode selected by the math CMake file.

## Risks
Vendor symbol names and control globals are target-specific and may drift with external libraries. Defining control globals locally avoids manual linking but must not collide with other definitions.

## Test/Build Signals
Successful compilation and linking of optional `Nv*` or `Amd*` benchmark variants validates the declarations and bitcode flags.
