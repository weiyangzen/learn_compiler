# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/thumb1/unorddf2.S

## Purpose
Implements the soft-float double-precision unordered comparison predicate.

## Important APIs/Data Structures
Exports/aliases `__aeabi_dcmpun`, `__unorddf2`. The ABI-visible result is `1` when either operand is NaN and `0` otherwise.

## Control Flow
The routine checks exponent and payload bits to detect NaNs. ARM hard-float PCS wrappers marshal VFP arguments to the integer-register softfp helper; Thumb-1 variants perform the same predicate with Thumb-1-compatible instruction sequences.

## Dependencies
Includes `../../assembly.h`, `../crt_endian.h`. Double variants depend on endian register naming from `crt_endian.h`; all variants depend on assembler macros from `assembly.h`.

## Integration Points
This is the unordered predicate used by compiler-generated floating comparison lowering and by AEABI unordered comparison names.

## Risks
Risks are false positives for infinities, false negatives for quiet or signaling NaNs, and register alias mistakes between single and double operand layouts.

## Test/Build Signals
Build signals are correct aliases to AEABI unordered names. Runtime tests should cover finite values, infinities, plus/minus zero, and representative NaN payloads in both operands.

## Source Notes
This report is based on the listed file only. The file has 61 source lines. Exported or macro-level symbols detected here: `__aeabi_dcmpun`, `__unorddf2`. Includes detected here: `../../assembly.h`, `../crt_endian.h`.
