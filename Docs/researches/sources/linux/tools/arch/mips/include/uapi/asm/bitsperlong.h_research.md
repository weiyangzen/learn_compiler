# Research: sources/linux/tools/arch/mips/include/uapi/asm/bitsperlong.h

## Purpose
This UAPI header maps MIPS `__BITS_PER_LONG` to the ABI-provided `_MIPS_SZLONG` value and then imports generic derived definitions.

## Important APIs/Data Structures
- Defines `__BITS_PER_LONG _MIPS_SZLONG`.
- Includes `<asm-generic/bitsperlong.h>`.

## Control Flow
There is no runtime flow. Word-size selection happens during preprocessing based on the MIPS ABI compiler macro.

## Dependencies
The header depends on `_MIPS_SZLONG` being defined by the compiler/toolchain ABI and on the generic bits-per-long header.

## Integration Points
UAPI and tools code use this to adapt to MIPS 32-bit and 64-bit ABIs.

## Risks
If `_MIPS_SZLONG` is unavailable in a non-MIPS cross-preprocessing context, inclusion fails or yields an undefined value. ABI mismatch here affects structure layout and syscall decoding.

## Test/Build Signals
Successful MIPS o32/n32/n64 preprocessing and expected `__BITS_PER_LONG` values for each ABI are the primary signals.
