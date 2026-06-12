# Research: sources/linux/include/uapi/linux/typelimits.h

## Purpose
This header exports kernel-style integer limit macros for use in UAPI contexts.

## Important APIs/Data Structures
`__KERNEL_INT_MAX` computes the maximum signed `int` value from an unsigned all-ones value shifted down by one bit. `__KERNEL_INT_MIN` derives the minimum signed `int` as negative max minus one. No structs or functions are exported.

## Control Flow
There is no runtime flow. The macros are compile-time constants used by headers or userspace code needing kernel-compatible integer bounds.

## Dependencies
The file is self-contained.

## Integration Points
It can be included by other exported headers that need portable signed-int limits without relying on libc definitions.

## Risks
The macros assume conventional two's-complement-style integer ranges. They should remain simple compile-time expressions and should not conflict with userspace names.

## Test/Build Signals
Build validation is inclusion in C and preprocessor contexts. Compile-time checks can compare the macros against expected `int` limits on supported architectures.
