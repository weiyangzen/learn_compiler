# Research: sources/linux/drivers/usb/host/ehci-npcm7xx.c

## Purpose
`ehci-npcm7xx.c` is the Nuvoton NPCM7xx EHCI host-controller platform driver. It provides minimal bus glue for an EHCI register block starting at resource offset zero, plus 32-bit DMA mask setup and system suspend/resume callbacks.

## Important APIs/Data Structures
- `ehci_npcm7xx_hc_driver` is initialized by `ehci_init_driver()` without overrides.
- `npcm7xx_ehci_hcd_drv_probe()` performs IRQ lookup, `dma_coerce_mask_and_coherent(DMA_BIT_MASK(32))`, HCD allocation, MMIO mapping, EHCI capability assignment, and `usb_add_hcd()`.
- `ehci_npcm7xx_drv_suspend()` and `ehci_npcm7xx_drv_resume()` wrap `ehci_suspend()` and `ehci_resume()`.
- `npcm7xx_ehci_id_table` matches `"nuvoton,npcm750-ehci"`.

## Control Flow
Module init checks for disabled USB, initializes the EHCI HCD driver, and registers the platform driver. Probe gets IRQ 0, configures a 32-bit coherent DMA mask, creates an HCD, maps resource 0 into `hcd->regs`, sets `hcd_to_ehci(hcd)->caps = hcd->regs`, adds the HCD with shared IRQ flags, and enables device wakeup. Remove calls `usb_remove_hcd()` and releases the HCD. PM suspend delegates to the EHCI core with wakeup policy from `device_may_wakeup()`, and resume calls `ehci_resume(hcd, false)`.

## Dependencies
This file depends on platform device resources, OF matching, DMA mask helpers, USB HCD core, and EHCI core lifecycle helpers from `ehci.h`. It has no local clock, reset, or PHY management, so those responsibilities must be handled by firmware or outer platform code.

## Integration Points
The driver binds OF nodes compatible with `"nuvoton,npcm750-ehci"` and exposes the standard platform-driver `.shutdown = usb_hcd_platform_shutdown`. Its EHCI integration is direct: the controller's resource base is both `hcd->regs` and the EHCI capability base, and the default EHCI reset path from `ehci_init_driver()` is used.

## Risks
The driver assumes resource 0 begins at EHCI capability registers and that no SoC-specific clock/reset/PHY sequence is required. Missing DMA mask setup would break common USB allocations, but the probe sets a 32-bit mask explicitly. There is limited error complexity; most failure paths converge on `usb_put_hcd()`.

## Test/Build Signals
Build coverage should enable OF platform support, Nuvoton NPCM7xx EHCI selection, and generic EHCI HCD code. Runtime validation is successful probe without `"init fail"` logs, visible root hub registration after `usb_add_hcd()`, suspend/resume paths returning zero, and clean remove/shutdown without leaked HCD state.
