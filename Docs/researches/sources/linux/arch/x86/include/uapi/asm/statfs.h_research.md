# Research: sources/linux/arch/x86/include/uapi/asm/statfs.h

## Purpose
Adds the x86 packing rule for compat `statfs64` structures while otherwise delegating to the generic `statfs` UAPI.

## Important APIs/Data Structures
The local API is `ARCH_PACK_COMPAT_STATFS64` after inclusion of `<asm-generic/statfs.h>`.

## Control Flow
Compile-time only. Consumers use the macro to enforce the x86-specific packed/aligned layout needed for compatibility ABIs.

## Dependencies
Depends on `asm-generic/statfs.h`.

## Integration Points
Supports filesystem stat ABI compatibility for x86, especially mixed-width userspace/kernel interactions.

## Risks
Packing mismatches would break `statfs64` structure interpretation on compat paths.

## Test/Build Signals
Build signal is correct preprocessing of filesystem UAPI headers.
