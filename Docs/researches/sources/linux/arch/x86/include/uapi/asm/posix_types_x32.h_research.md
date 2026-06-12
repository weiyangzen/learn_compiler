# Research: sources/linux/arch/x86/include/uapi/asm/posix_types_x32.h

## Purpose
Defines the x32-specific long-width overrides layered on top of the 64-bit x86 POSIX type set.

## Important APIs/Data Structures
The notable typedefs are `__kernel_long_t` and `__kernel_ulong_t`, after inclusion of `posix_types_64.h`.

## Control Flow
Compile-time only. This header adapts the otherwise 64-bit oriented type family to the x32 ABI’s ILP32 model.

## Dependencies
Depends on `asm/posix_types_64.h`.

## Integration Points
Used when `posix_types.h` detects `__ILP32__`, giving x32 userspace the correct type widths.

## Risks
x32 ABI mismatches are easy to miss; wrong long widths would break structure layout and syscall argument expectations for x32 programs.

## Test/Build Signals
Build signal is correct preprocessing for x32-targeted toolchains.
