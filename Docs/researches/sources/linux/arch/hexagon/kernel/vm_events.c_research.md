# Research: sources/linux/arch/hexagon/kernel/vm_events.c

## Purpose
This file provides C-side helpers for Hexagon VM events, primarily register reporting and generic interrupt dispatch from saved register state. It is a narrow adapter between low-level VM entry assembly and generic kernel IRQ handling.

## Important APIs/Data Structures
The two key interfaces are `show_regs(struct pt_regs *regs)` and `arch_do_IRQ(struct pt_regs *regs)`. `show_regs()` formats the saved event and register state for diagnostics, while `arch_do_IRQ()` turns the saved cause context into a generic IRQ handling call.

## Control Flow
On interrupt entry, assembly hands the saved `pt_regs` block to `arch_do_IRQ()`, which determines the active IRQ and dispatches it through generic interrupt infrastructure. Diagnostic paths can call `show_regs()` to dump the saved machine state after traps or faults.

## Dependencies
The file depends on generic kernel, scheduler debug, IRQ, and hardirq headers plus `asm/registers.h`. It assumes the VM entry layer has already saved a complete and correctly formatted `pt_regs`.

## Integration Points
`vm_entry.S` is the direct caller, `irq_cpu.c` provides the IRQ chip beneath generic handling, and `traps.c` shares `show_regs()` for fault diagnostics. The saved-register layout comes from the UAPI-visible register definitions.

## Risks
Incorrect IRQ extraction or register formatting can misroute interrupts or obscure debugging information during faults. Since this code runs in interrupt context, it must also avoid introducing heavy or unsafe behavior.

## Test/Build Signals
The file is always built as part of the VM support cluster. Runtime signals include working device and timer IRQ dispatch and readable register dumps during exception reporting.
