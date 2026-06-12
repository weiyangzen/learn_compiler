# Research: sources/linux/drivers/irqchip/irq-sa11x0.c

## Purpose
This file provides legacy non-DT IRQ initialization for the SA11x0 interrupt controller, including mask/unmask operations, wake delegation, top-level dispatch, and syscore suspend/resume.

## Important APIs/data structures
- `sa1100_normal_chip` masks, unmasks, acks by masking, and delegates wake setup to `sa11x0_sc_set_wake()`.
- `sa1100_normal_irqdomain` is a 32-entry simple domain created by `sa11x0_init_irq_nodt()`.
- `struct sa1100irq_state` caches `ICMR`, `ICLR`, and `ICCR` across suspend.
- `sa1100_handle_irq()` scans pending-and-enabled bits and dispatches the first set hwirq repeatedly.

## Control flow
`sa11x0_init_irq_nodt()` maps the controller, masks all interrupts, selects IRQ rather than FIQ, enables the controller control bit required for wait-on-irq, creates a simple domain with a legacy base, and installs the exception handler. The handler reads `ICIP` and `ICMR`, handles the first enabled pending bit, and loops until none remain. Syscore suspend saves registers and disables GPIO-based interrupts; resume restores saved controller state.

## Dependencies
The driver depends on legacy SA11x0 platform initialization, MMIO access, simple IRQ domains, ARM exception IRQ setup, syscore operations, and SA1100 power/wake helper APIs.

## Integration points
The public entry point is `sa11x0_init_irq_nodt()` from `linux/irqchip/irq-sa11x0.h`, used by non-device-tree SA11x0 machine setup. Wake configuration is delegated to the SA11x0 system controller layer.

## Risks
This is singleton legacy setup with no device-managed cleanup. IRQ ack masks internal IRQs rather than clearing device status, so device drivers must clear their source conditions. Suspend masks GPIO-based interrupts using a fixed bit mask, which assumes the classic SA1100 interrupt layout.

## Test/build signals
Runtime signals include successful legacy domain creation with 32 IRQs, correct dispatch from `ICIP & ICMR`, all interrupts initially masked, wake setup reaching `sa11x0_sc_set_wake()`, and controller register restoration across suspend/resume.
