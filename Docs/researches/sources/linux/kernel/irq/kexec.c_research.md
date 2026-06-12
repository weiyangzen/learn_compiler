# Research: sources/linux/kernel/irq/kexec.c

## Purpose
`kexec.c` provides the IRQ shutdown helper used before entering a kexec kernel. Its job is to quiesce all started interrupt lines so the next kernel does not inherit active, forwarded, or still-enabled interrupts from the old kernel.

## Important APIs/Data Structures
- `machine_kexec_mask_interrupts()` is the sole exported behavior in this file.
- It iterates descriptors with `for_each_irq_desc()`, obtains the chip through `irq_desc_get_chip()`, checks started state with `irqd_is_started()`, optionally clears `IRQCHIP_STATE_ACTIVE`, and shuts the descriptor down with `irq_shutdown()`.
- It may call a chip `irq_eoi` callback when the interrupt is in progress.

## Control Flow
The function scans every IRQ descriptor, skips descriptors without a chip or without started IRQ data, optionally tries to clear the active state for VM-forwarded interrupts when `CONFIG_GENERIC_IRQ_KEXEC_CLEAR_VM_FORWARD` is enabled, sends EOI for in-progress IRQs if the active-state clear did not replace that work, and finally calls `irq_shutdown()` to mask/disable the IRQ.

## Dependencies
This code depends on descriptor iteration, IRQ-chip callbacks, the generic irqchip state API implemented in `manage.c`, and shutdown helpers from the IRQ internals. The VM-forwarding behavior depends on `irq_set_irqchip_state()` support in the underlying chip.

## Integration Points
The machine kexec path invokes `machine_kexec_mask_interrupts()` as part of preparing the platform for the new kernel image. It integrates with interrupt controllers through `irq_eoi`, state clearing, and shutdown callbacks rather than knowing controller-specific details.

## Risks
If an irqchip lacks active-state management or EOI support, only shutdown is performed, which may leave hardware-specific active state to firmware or the new kernel. The function walks all descriptors and assumes IRQ chip callbacks are safe in the kexec shutdown context. Forwarded interrupt handling is conditional, so behavior differs by configuration.

## Test/Build Signals
Build coverage depends on the generic IRQ core and optionally `CONFIG_GENERIC_IRQ_KEXEC_CLEAR_VM_FORWARD`. Useful runtime signals are clean kexec boots without stuck interrupt reports, absence of warnings from irqchip state operations, and successful VM-forwarded interrupt teardown on platforms that support the active-state clear path.
