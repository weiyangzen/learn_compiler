# Research: sources/linux/arch/powerpc/math-emu/fsubs.c

## Purpose
Subtracts in soft-fp and packs the result as single precision, matching the architected `fsubs` behavior.

## Important APIs/Data Structures
Important macros are `FP_SUB_D` and `__FP_PACK_DS`, with double-format unpacked operands and a single-format packed destination representation.

## Control Flow
The function unpacks both source doubles, subtracts, packs to single precision in `frD`, and returns soft-fp exception flags.

## Dependencies
Depends on `soft-fp`, `double.h`, and `single.h`.

## Integration Points
Hooked up by `math.c` to the `FSUBS` opcode.

## Risks
Single-result packing is the main subtlety; rounding and exception propagation must stay synchronized with dispatcher expectations.

## Test/Build Signals
Full emulation build only.
