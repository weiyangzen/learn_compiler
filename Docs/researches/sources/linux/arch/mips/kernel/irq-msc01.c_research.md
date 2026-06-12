# Research: sources/linux/arch/mips/kernel/irq-msc01.c

## Purpose
This file supports the MIPS SOC-it MSC01 interrupt controller. It initializes per-line edge/level behavior, exposes mask/unmask/ack operations, and dispatches controller-generated vectors into the generic MIPS IRQ core.

## Important APIs/Data Structures
- `_icctrl_msc` stores the mapped controller base and `irq_base` offsets Linux IRQ numbering.
- `msc_levelirq_type` and `msc_edgeirq_type` define different ack behavior for level versus edge sources.
- `init_msc_irqs()` consumes an `msc_irqmap_t` array describing line type and priority level.

## Control Flow
- `init_msc_irqs()` maps the controller, resets it, installs `board_bind_eic_interrupt`, then iterates the caller-provided map to attach each IRQ to the proper chip and flow handler.
- `ll_msc_irq()` reads the controller vector register and dispatches valid vectors to `do_IRQ()`.
- Masking/unmasking writes the low or high enable/disable register based on whether the line index is below 32.
- Edge ack on VEIC systems additionally toggles the support register to clear the edge latch.

## Dependencies
- Uses raw MMIO register offsets from `<asm/msc01_ic.h>`.
- Integrates with board-level EIC binding via `board_bind_eic_interrupt`.
- Relies on CPU mode information such as `cpu_has_veic`.

## Integration Points
- Sits between platform IRQ setup code and the generic Linux IRQ subsystem.
- The map-driven initialization lets board code define how SOC-it lines should be exposed to Linux.

## Risks
- The register protocol differs between VEIC and non-VEIC systems, so using the wrong mode would produce bad acknowledge semantics.
- `ll_msc_irq()` silently ignores vectors `>= 64`, which is safe for spurious interrupts but can hide misconfiguration.

## Test/Build Signals
- Successful init should reset the controller, register chips/handlers, and enable generation via `MSC01_IC_GENA`.
- Runtime coverage comes from dispatching both edge and level interrupts and verifying EOI behavior on VEIC and non-VEIC hardware.
