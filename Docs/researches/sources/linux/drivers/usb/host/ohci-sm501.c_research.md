# Research: sources/linux/drivers/usb/host/ohci-sm501.c

## Purpose
`ohci-sm501.c` is platform glue for the SM501 OHCI controller. It handles SM501 register/local-memory resources, configures USB HCD local memory, powers and unmasks the SM501 USB host unit, and wires PM to shared OHCI suspend/resume.

## Important APIs/data structures
- `ohci_sm501_hc_driver` is a complete HCD driver using shared OHCI callbacks with SM501 init/start wrappers.
- Probe expects two memory resources: OHCI registers and SM501 local memory.
- `usb_hcd_setup_local_mem()` makes usbcore bounce transfer buffers into SM501-local memory.
- SM501 integration uses `sm501_unit_power()` and `sm501_modify_reg()`.

## Control flow
Probe gets IRQ, reserves the local-memory resource, creates the HCD, reserves/maps register MMIO, initializes OHCI state, configures local memory, calls `usb_add_hcd()`, enables wakeup, powers the SM501 USB host gate, and unmasks its interrupt. Remove removes the HCD, unmaps/releases resources, masks interrupts, powers off the USB host gate, and releases local memory. PM suspend/resume calls shared OHCI PM helpers and powers the SM501 unit off/on.

## Dependencies
Depends on platform resources, SM501 MFD APIs/register definitions, USB HCD local-memory support, shared OHCI internals, and PM when enabled.

## Integration points
Conditionally included by `ohci-hcd.c` under `CONFIG_MFD_SM501`. The local-memory setup affects descriptor allocation in `ohci-mem.c` and transfer-buffer handling in usbcore.

## Risks
Power and interrupt unmasking happen after `usb_add_hcd()`, so ordering changes could expose inactive hardware to the shared core. Local-memory offsets must be correct relative to the parent resource. Shared IRQ use (`IRQF_SHARED`) requires the common interrupt handler to behave correctly when the interrupt is not from this controller.

## Test/build signals
Build with SM501 MFD and OHCI. Runtime signals include successful reservation of both memory resources, correct local-memory DMA behavior, enumeration after unit power enable, clean interrupt mask/power-off on remove, and suspend/resume restoring controller access.
