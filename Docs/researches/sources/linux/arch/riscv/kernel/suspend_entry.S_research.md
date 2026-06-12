# Research: sources/linux/arch/riscv/kernel/suspend_entry.S

## Purpose
This file provides RISC-V architecture assembly support in `sources/linux/arch/riscv/kernel/suspend_entry.S`. Save registers (except A0 and T0-T6) REG_S	ra, (SUSPEND_CONTEXT_REGS + PT_RA)(a0) REG_S	sp, (SUSPEND_CONTEXT_REGS + PT_SP)(a0) REG_S	gp, (SUSPEND_CONTEXT_REGS + PT_GP)(a0) REG_S	tp, (SUSPEND_CONTEXT_REGS + PT_TP)(a0)

## Important APIs/Data Structures
The file exposes a small interface whose important surface area is mostly its symbol names, labels, and inclusion in the surrounding arch build rules.

## Control Flow
The file is mostly linear assembly or script logic with a small number of entry labels. The terminating path returns control directly to a caller, trap exit, or firmware interface after restoring the required state.

## Dependencies
Primary headers: `<linux/linkage.h>`, `<linux/cfi_types.h>`, `<asm/asm.h>`, `<asm/asm-offsets.h>`, `<asm/assembler.h>`, `<asm/csr.h>`.

## Integration Points
Integration is symbol-driven: labels and generated names here must match the surrounding C declarations, linker script references, or Kbuild targets.

## Risks
The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery. Assembly and linker-visible symbol drift is high risk because register-save conventions and section layouts must stay in exact sync with the C side.

## Test/Build Signals
No dedicated harness is defined in this file alone; the main signal is whether the object is reachable from the arch build and whether any init or exported entry point compiles cleanly.
