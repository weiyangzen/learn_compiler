# Research: sources/linux/arch/sparc/kernel/irq.h

## Purpose
Declares SPARC32 interrupt data structures and platform hooks used by the IRQ implementation. It centralizes the virtual-IRQ bucket model, per-platform interrupt-register layouts, and platform-specific timer/IRQ configuration callbacks.

## Important APIs/Data Structures
- `struct irq_bucket` represents one virtual IRQ and its linked-list chaining by PIL.
- `irq_map[]` is the per-hardware-id to bucket mapping table sized for sun4d.
- `struct sun4m_irq_percpu` and `struct sun4m_irq_global` describe MMIO interrupt register layouts.
- `struct sparc_config` holds platform IRQ/timer methods and feature flags such as `FEAT_L10_CLOCKSOURCE`.
- Declares `irq_alloc()`, `irq_link()`, `irq_unlink()`, `handler_irq()`, `sparc_floppy_irq()`, and platform-specific helpers.

## Control Flow
- Header only; it defines the data and function contracts that `irq_32.c` and platform IRQ files implement.

## Dependencies
- Pulls in `linux/platform_device.h` and `asm/cpu_type.h`.

## Integration Points
- Shared between generic SPARC32 IRQ code and platform-specific implementations for sun4m, sun4d, and LEON.
- Also consumed by low-level assembly entry code through the functions and structure layout it advertises.

## Risks
- `irq_bucket` and register-layout structures are de facto ABI shared with other C and assembly code.
- `sparc_config` correctness determines which timer/IRQ backend is active at boot.

## Test/Build Signals
- Build signal is successful compilation across all SPARC32 IRQ backends.
- Runtime signals are correct platform selection in `init_IRQ()` and stable handler chaining by PIL.
