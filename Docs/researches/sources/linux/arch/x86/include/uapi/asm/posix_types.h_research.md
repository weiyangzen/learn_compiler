# Research: sources/linux/arch/x86/include/uapi/asm/posix_types.h

## Purpose
Selects the appropriate x86 POSIX type definitions for userspace based on compilation mode.

## Important APIs/Data Structures
The meaningful interface is the preprocessor dispatch to `posix_types_32.h`, `posix_types_x32.h`, or `posix_types_64.h`.

## Control Flow
Compile-time control flow branches on `__i386__` and `__ILP32__` to choose the ABI-specific underlying type header.

## Dependencies
Depends directly on the three ABI-specific x86 POSIX type headers.

## Integration Points
Ensures libc and UAPI consumers receive types that match the chosen x86 ABI without needing to know the per-ABI header names.

## Risks
Wrong dispatch would corrupt userspace ABI by changing type widths for IDs, devices, or mode values.

## Test/Build Signals
Build signal is correct preprocessing under 32-bit, x32, and 64-bit toolchains.
