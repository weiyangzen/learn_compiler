# Research: sources/linux/tools/arch/powerpc/include/uapi/asm/bitsperlong.h

## Purpose
This UAPI header defines PowerPC userspace `long` width based on whether the compiler targets 64-bit PowerPC.

## Important APIs/Data Structures
- Defines `__BITS_PER_LONG 64` when `__powerpc64__` is set.
- Defines `__BITS_PER_LONG 32` otherwise.
- Includes `<asm-generic/bitsperlong.h>`.

## Control Flow
There is no runtime flow. The width is selected by preprocessor target macro.

## Dependencies
It depends on the compiler target macro and generic bits-per-long definitions.

## Integration Points
PowerPC UAPI layout, syscall decoding, and tools headers rely on this width selection.

## Risks
Building with mismatched target macros yields wrong ABI sizes. The tools copy must match kernel UAPI behavior for both ppc32 and ppc64.

## Test/Build Signals
Successful preprocessing for ppc32 and ppc64 with expected `__BITS_PER_LONG` values is the main signal.
