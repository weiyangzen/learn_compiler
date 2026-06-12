# Research: sources/linux/arch/arm/kernel/fiqasm.S

## Purpose
Provides the tiny assembly helpers that save and restore banked FIQ registers to and from a `pt_regs`-shaped structure.

## Important APIs/Data Structures
Exports `__set_fiq_regs` and `__get_fiq_regs`. Operates on the FIQ banked register set through privileged mode switching and `struct pt_regs` layout expectations.

## Control Flow
Each helper enters the appropriate banked-register context, performs ordered loads or stores of FIQ-specific registers, and returns. The code is intentionally minimal because it supports the higher-level FIQ ownership logic in `fiq.c`.

## Dependencies
Depends on ARM assembler/linkage macros and the register layout assumptions shared with `fiq.c`.

## Integration Points
Used by `fiq.c` to snapshot the default FIQ context and restore a previous owner’s banked registers during ownership transitions.

## Risks
Banked register manipulation is architecture-sensitive. Any mismatch with the expected save area layout corrupts FIQ state across handler swaps.

## Test/Build Signals
There are no direct self-tests. Working FIQ handler save/restore across ownership changes is the practical runtime signal.
