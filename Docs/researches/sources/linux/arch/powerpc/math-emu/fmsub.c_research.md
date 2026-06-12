# Research: sources/linux/arch/powerpc/math-emu/fmsub.c

## Purpose
Implements double-precision multiply-subtract through a multiply followed by add with the already-signed B operand, preserving PowerPC invalid-flag behavior.

## Important APIs/Data Structures
Uses the same unpacked A/B/C/T/R soft-fp variables and `EFLAG_VXIMZ` / `EFLAG_VXISI` checks as the add variant, but the effective dataflow corresponds to the subtract form defined by the instruction encoding.

## Control Flow
The helper unpacks operands, checks `inf * 0`, computes `T = A * C`, tests the intermediate-vs-B infinity combination, adds the values in the signed form required by this opcode, packs the result, and returns exceptions.

## Dependencies
Depends on the same soft-fp double machinery as `fmadd.c`.

## Integration Points
Called by the dispatcher for `FMSUB`.

## Risks
Multiply-add family helpers are visually similar, so sign mistakes are the main maintenance hazard. The semantic difference from `fmadd.c` is concentrated in how B participates in the final add/sub path.

## Test/Build Signals
Compiled only with full emulation.
