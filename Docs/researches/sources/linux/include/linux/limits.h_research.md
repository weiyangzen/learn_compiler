# Research: sources/linux/include/linux/limits.h

## Purpose
`limits.h` centralizes kernel numeric limit macros for common scalar, size, physical address, and resource-size types while also exposing UAPI and vDSO limits.

## Important APIs/Data Structures
It includes UAPI limits, kernel types, and vDSO limits, then defines `SIZE_MAX`, `SSIZE_MAX`, `PHYS_ADDR_MAX`, `RESOURCE_SIZE_MAX`, and signed/unsigned 8-, 16-, 32-, and 64-bit min/max constants.

## Control Flow
There is no runtime flow. The macros compute maxima with casts and bitwise complement so values match the target C type width.

## Dependencies
It depends on `uapi/linux/limits.h`, `linux/types.h`, and `vdso/limits.h`.

## Integration Points
Generic kernel code includes this file for bounds checks, allocation limits, resource sizing, and type-safe maximum constants. `libfdt_env.h` also maps libfdt integer maximums to values from this header.

## Risks
Macros must preserve type correctness; incorrect casts can change signedness or width in comparisons. Architecture-specific type widths for `phys_addr_t` and `resource_size_t` affect the resulting maxima.

## Test/Build Signals
Compile-time assertions in type-sensitive code are useful signals. Broad architecture builds, especially 32-bit versus 64-bit and different physical-address widths, validate macro behavior.
