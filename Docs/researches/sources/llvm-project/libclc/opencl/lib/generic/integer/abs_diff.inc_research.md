# Research: sources/llvm-project/libclc/opencl/lib/generic/integer/abs_diff.inc

## Purpose
Implements OpenCL integer absolute difference and returns the unsigned generic type.

## Important APIs/Data Structures
Important entry points/data structures are functions `abs_diff`.

## Control Flow
Control flow is a compact wrapper around the listed entry point, relying on the surrounding generated generic-type include to instantiate scalar and vector overloads.

## Dependencies
It depends on libclc helpers `__clc_abs_diff`; libclc type, overload, and gentype macros.

## Integration Points
It is included by OpenCL `.cl` frontend files listed from `opencl/lib/generic/CMakeLists.txt`, contributing public OpenCL builtin implementations.

## Risks
Primary risks are macro-expanded code can compile for one type or vector width while failing for another.

## Test/Build Signals
Test/build signals include successful libclc device-library compilation for all enabled vector widths.
