# Research: sources/linux/drivers/usb/host/ehci-ps3.c

## Purpose
`ehci-ps3.c` is the PlayStation 3 EHCI host-controller driver. It integrates the generic EHCI core with PS3 hypervisor-managed system-bus devices, including hypervisor device open/close, DMA/MMIO region creation, IO IRQ setup, big-endian MMIO, and PS3-specific internal register programming after EHCI reset.

## Important APIs/Data Structures
- `ps3_ehci_setup_insnreg()` writes PS3 EHCI internal setup registers to apply errata fix 316 after controller reset.
- `ps3_ehci_hc_reset()` sets `ehci->big_endian_mmio`, assigns `ehci->caps = hcd->regs`, calls `ehci_setup()`, then reapplies the PS3 INSNREG workaround.
- `ps3_ehci_hc_driver` is a direct `hc_driver` using standard EHCI callbacks with the PS3 reset override.
- `ps3_ehci_probe()` opens PS3 hypervisor resources, creates DMA/MMIO mappings, sets up virtual IRQ, creates and registers the HCD.
- `ps3_ehci_remove()` tears down HCD, mappings, IRQ, MMIO/DMA regions, and hypervisor device state.

## Control Flow
Probe rejects disabled USB, opens the hypervisor device, creates DMA and MMIO regions, sets up an IO IRQ, assigns a 32-bit DMA mask, creates the HCD, records logical-parition MMIO resource addresses, requests the memory region, ioremaps it, stores HCD drvdata, and calls `usb_add_hcd()`. EHCI reset uses big-endian MMIO and reinitializes internal PS3 registers because host-controller reset clears them. Remove gets the HCD from system-bus drvdata, removes it, clears drvdata, unmaps MMIO, releases memory, frees HCD, destroys IRQ, frees MMIO/DMA regions, and closes the hypervisor device.

## Dependencies
This file depends on PS3 firmware/system-bus APIs from `<asm/ps3.h>`, hypervisor DMA/MMIO/IRQ setup, USB HCD core, EHCI callbacks, and big-endian write helpers. It assumes PS3-specific resource structures provide `d_region`, `m_region`, and `interrupt_id`.

## Integration Points
The driver uses a PS3 system-bus device rather than PCI or platform bus glue. EHCI integration is direct through `ps3_ehci_hc_driver` and the reset override. The PS3 errata workaround is intentionally repeated after `ehci_setup()` because EHCI reset or light reset clears the internal setup registers.

## Risks
The probe path has many external resource steps and must unwind in exact reverse order; failures map several hypervisor/MMIO errors to `-EPERM`. The code uses `BUG_ON("check region type")` on an unexpected DMA-region failure, which is severe. Big-endian MMIO is mandatory. The memory-region request logs failure but continues, so overlapping ownership can be diagnostic rather than fatal.

## Test/Build Signals
Build signals include PS3 platform firmware support and EHCI core. Runtime signals include successful hypervisor open, DMA/MMIO region creation, IRQ setup, HCD registration, stable operation after reset with INSNREG values restored, and clean remove without stale PS3 system-bus drvdata or leaked virtual IRQs.
