# Research: sources/linux/arch/alpha/kernel/irq_impl.h

## Purpose
This header declares the internal interface between Alpha-generic IRQ code and the platform/chipset-specific interrupt-controller implementations in this directory.

## Important APIs/Data Structures
- Constant `RTC_IRQ` set to IRQ 8.
- Dispatch front-end declarations: `isa_device_interrupt()`, `isa_no_iack_sc_device_interrupt()`, `srm_device_interrupt()`, `pyxis_device_interrupt()`.
- Initialization declarations: `init_srm_irqs()`, `init_pyxis_irqs()`, `init_rtc_irq()`, `common_init_isa_dma()`, `init_i8259a_irqs()`.
- PIC chip API declarations: `i8259a_enable_irq()`, `i8259a_disable_irq()`, `i8259a_mask_and_ack_irq()`, and `i8259a_irq_type`.
- Generic handoff declaration `handle_irq(int irq)`.

## Control Flow
The header itself has no executable flow, but it defines the layering: architecture entry code and machine vectors call chipset front-ends, those front-ends resolve a hardware interrupt to a Linux IRQ number, and then hand off to `handle_irq()`. Initialization flows use these declarations to combine generic setup (`init_rtc_irq`, `common_init_isa_dma`) with chipset-specific registration.

## Dependencies
- Includes generic kernel IRQ headers `<linux/interrupt.h>`, `<linux/irq.h>`, and `<linux/profile.h>`.
- Relies on implementations in `irq.c`, `irq_alpha.c`, `irq_i8259.c`, `irq_pyxis.c`, and `irq_srm.c`.

## Integration Points
- Shared include for essentially all Alpha IRQ implementation files in this subset.
- Provides the common contract platform machine-vector code uses to assemble a complete IRQ stack.

## Risks
- Any signature drift between declarations here and definitions in the corresponding C files would break build or subtly mis-wire IRQ setup.
- The header has minimal abstraction; platform code must know which front-end to call and how Linux IRQ numbering is partitioned.

## Test/Build Signals
- Build signals: compilation across the Alpha IRQ files validates the cross-file interface declared here.
- Runtime signals are indirect, appearing as failed IRQ registration or bad dispatch if declarations and implementations diverge.
- No tests exist in the header.
