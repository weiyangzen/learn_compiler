# Research: sources/llvm-project/libclc/opencl/lib/generic/math/ldexp.inc

## Purpose
Implements OpenCL `ldexp`, scaling floating values by powers of two from integer exponents.

## Important APIs/Data Structures
Important entry points/data structures are functions `ldexp`. `__CLC_SCALAR` gates scalar bodies before vector forms are produced by gentype include machinery.

## Control Flow
Control flow is a compact wrapper around the listed entry point, relying on the surrounding generated generic-type include to instantiate scalar and vector overloads.

## Dependencies
It depends on libclc helpers `__clc_ldexp`; libclc type, overload, and gentype macros.

## Integration Points
It is included by OpenCL `.cl` frontend files listed from `opencl/lib/generic/CMakeLists.txt`, contributing public OpenCL builtin implementations.

## Risks
Primary risks are polynomial constants and range-reduction thresholds are accuracy-sensitive.

## Test/Build Signals
Test/build signals include successful libclc device-library compilation for all enabled vector widths; numerical conformance checks around zeros, infinities, NaNs, subnormals, and threshold values.
