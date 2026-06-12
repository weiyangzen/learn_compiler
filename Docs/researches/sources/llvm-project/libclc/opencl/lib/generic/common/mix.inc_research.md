# Research: sources/llvm-project/libclc/opencl/lib/generic/common/mix.inc

## Purpose
Implements OpenCL `mix` linear interpolation for scalar and vector interpolation factors.

## Important APIs/Data Structures
Important entry points/data structures are functions `mix`. `__CLC_SCALAR` gates scalar bodies before vector forms are produced by gentype include machinery. The implementation relies on `__clc_mad`/`__clc_fma` polynomial evaluation for accuracy and contraction control.

## Control Flow
Control flow is a compact wrapper around the listed entry point, relying on the surrounding generated generic-type include to instantiate scalar and vector overloads.

## Dependencies
It depends on libclc helpers `__clc_mad`; libclc type, overload, and gentype macros.

## Integration Points
It is included by OpenCL `.cl` frontend files listed from `opencl/lib/generic/CMakeLists.txt`, contributing public OpenCL builtin implementations.

## Risks
Primary risks are macro-expanded code can compile for one type or vector width while failing for another.

## Test/Build Signals
Test/build signals include successful libclc device-library compilation for all enabled vector widths.
