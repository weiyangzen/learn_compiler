# Research: sources/linux/arch/riscv/kernel/crash_save_regs.S

## Purpose
Saves the current architectural register state into a `pt_regs` image during crash handling.

## Important APIs/Data Structures
- Assembly entry `riscv_crash_save_regs`.
- Uses offsets from `asm-offsets.h` to populate `pt_regs` fields.
- Reads CSR state such as status, EPC, bad address, cause, and scratch.

## Control Flow
The routine stores general-purpose registers and relevant trap CSRs into the destination register frame sequentially. It is a straight-line save path intended for crash-time use where minimal dependencies and predictability matter.

## Dependencies
Depends on CSR definitions, pt_regs offset constants, and linkage/assembly helpers.

## Integration Points
Called from crash shutdown paths so the crashing CPU’s state can be preserved before handing control to crash dump logic or a capture kernel.

## Risks
- Any mismatch with the current `pt_regs` layout corrupts saved crash state.
- Because it runs in crash context, there is little tolerance for faults or secondary dependencies.

## Test/Build Signals
- Consumed by crash handling code in this subset and validated indirectly by useful register content in crash dumps.
