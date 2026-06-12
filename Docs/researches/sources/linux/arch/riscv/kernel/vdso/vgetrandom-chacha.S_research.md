# Research: sources/linux/arch/riscv/kernel/vdso/vgetrandom-chacha.S

## Purpose
This file provides RISC-V vDSO support in `sources/linux/arch/riscv/kernel/vdso/vgetrandom-chacha.S`. Based on arch/loongarch/vdso/vgetrandom-chacha.S. 	a0: output bytes 	a1: 32-byte key input 	a2: 8-byte counter input/output 	a3: number of 64-byte blocks to write to output

## Important APIs/Data Structures
The file exposes a small interface whose important surface area is mostly its symbol names, labels, and inclusion in the surrounding arch build rules.

## Control Flow
The file is mostly linear assembly or script logic with a small number of entry labels. The terminating path returns control directly to a caller, trap exit, or firmware interface after restoring the required state.

## Dependencies
Primary headers: `<asm/asm.h>`, `<linux/linkage.h>`, `<asm/assembler.h>`.

## Integration Points
Integration is symbol-driven: labels and generated names here must match the surrounding C declarations, linker script references, or Kbuild targets.

## Risks
The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery. Assembly and linker-visible symbol drift is high risk because register-save conventions and section layouts must stay in exact sync with the C side.

## Test/Build Signals
vDSO files additionally depend on the specialized link stage, generated offsets, and stripped shared-object packaging to become the in-memory user mapping.
