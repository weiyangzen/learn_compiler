# Research: sources/linux/arch/x86/include/uapi/asm/bitsperlong.h

## Purpose
Provides the x86 UAPI bridge to generic `BITS_PER_LONG` definitions.

## Important APIs/Data Structures
The substantive API is the inclusion of `<asm-generic/bitsperlong.h>` under the x86 include guard.

## Control Flow
Compile-time only: userspace or exported headers include this file to inherit the generic bitness contract appropriate for the target ABI.

## Dependencies
Directly depends on `asm-generic/bitsperlong.h`.

## Integration Points
Supports UAPI consumers that need consistent word-size constants while still including headers through the x86 architecture namespace.

## Risks
Very low local risk; issues would generally come from ABI mismatch between target compilation mode and included header set.

## Test/Build Signals
Build signal is successful preprocessing of x86 UAPI headers for 32-bit, 64-bit, or x32 targets.
