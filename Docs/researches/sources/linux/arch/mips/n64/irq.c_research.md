# Research: sources/linux/arch/mips/n64/irq.c

## Purpose
Installs the Nintendo 64 board’s interrupt initialization hook.

## Important APIs/data structures
- `arch_init_irq()` is the only function and calls `mips_cpu_irq_init()`.

## Control flow
IRQ initialization is delegated entirely to the generic MIPS CPU interrupt setup. The file exists so the N64 platform provides the required board-specific entry point without adding extra controller logic.

## Dependencies
Depends on generic interrupt headers and the CPU IRQ initialization helper from `asm/irq_cpu.h`.

## Integration points
This hook is invoked by the architecture boot sequence after platform selection. Other N64 code assumes CPU IRQ lines are available once it returns.

## Risks
The simplicity means all non-CPU interrupt complexity must be handled elsewhere. If the N64 ever needed custom interrupt-controller setup, this file would currently omit it.

## Test/build signals
The only signal is successful linkage of `arch_init_irq()` and normal CPU interrupt delivery on boot.
