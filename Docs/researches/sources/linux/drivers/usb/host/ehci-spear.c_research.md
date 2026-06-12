# Research: sources/linux/drivers/usb/host/ehci-spear.c

## Purpose
`ehci-spear.c` is the ST SPEAr SoC EHCI platform driver. It provides a small clock-aware wrapper around the generic EHCI core for `"st,spear600-ehci"` devices, including 32-bit DMA mask setup and suspend/resume delegation.

## Important APIs/Data Structures
- `struct spear_ehci` stores the USB host clock in EHCI private data.
- `to_spear_ehci()` casts `hcd_to_ehci(hcd)->priv` to the private structure.
- `spear_ehci_hcd_drv_probe()` configures IRQ, DMA mask, clock, HCD, MMIO, capability pointer, clock enable, and HCD registration.
- `ehci_spear_drv_suspend()` and `ehci_spear_drv_resume()` wrap `ehci_suspend()` and `ehci_resume()`.
- `spear_overrides.extra_priv_size` allocates private data through `ehci_init_driver()`.

## Control Flow
Module init initializes the EHCI driver with private storage and registers the platform driver. Probe rejects disabled USB, gets IRQ, coerces a 32-bit coherent DMA mask, gets the mandatory unnamed interface clock, creates the HCD, maps resource 0, stores the clock in private data, sets `hcd_to_ehci(hcd)->caps = hcd->regs`, enables the clock, calls `usb_add_hcd()`, and enables wakeup. Remove removes the HCD, disables the clock, and releases the HCD. PM suspend/resume call the EHCI core.

## Dependencies
The file depends on common clock APIs, DMA mapping helpers, OF/platform devices, USB HCD core, and EHCI core initialization. It assumes no separate reset or PHY management in this glue layer.

## Integration Points
The OF compatible is `"st,spear600-ehci"`, platform alias is `"spear-ehci"`, and shutdown uses `usb_hcd_platform_shutdown`. EHCI integration is through `ehci_init_driver()` with private storage and default reset behavior, with capability registers at resource base offset zero.

## Risks
The unnamed clock is mandatory; missing or deferred clock provider blocks probe. There is no reset/PHY sequencing here, so platform firmware or other drivers must prepare the block. The driver sets a fixed 32-bit DMA mask. Error unwind disables the clock only if `usb_add_hcd()` fails after clock enable.

## Test/Build Signals
Build signals include SPEAr platform, clock, OF, DMA mapping, and EHCI core. Runtime signals include successful clock enable before HCD add, no `"init fail"` probe messages, root hub enumeration, suspend/resume success through EHCI core, and clock disable during remove.
