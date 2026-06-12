# Research: sources/linux/drivers/usb/host/ehci-omap.c

## Purpose
`ehci-omap.c` is the OMAP3/OMAP4 USBHOST EHCI bus-glue driver. It connects TI OMAP EHCI hardware to the generic EHCI core while handling parent-provided platform data, per-port PHY references, runtime PM, DMA mask setup, and an OMAP3 suspend-resume register workaround.

## Important APIs/Data Structures
- `struct omap_hcd` is EHCI private data and stores an array of per-port `struct usb_phy *` plus `nports`.
- `ehci_omap_overrides.extra_priv_size` allocates `struct omap_hcd` in `struct ehci_hcd::priv`.
- `ehci_hcd_omap_probe()` is the main setup path: platform data discovery, IRQ/MMIO/DMA setup, HCD allocation, PHY initialization by port mode, runtime PM, workaround register write, and `usb_add_hcd()`.
- `ehci_write()` writes raw OMAP EHCI INSN registers, especially `EHCI_INSNREG04_DISABLE_UNSUSPEND`.
- `ehci_hcd_omap_remove()` reverses HCD registration, PHY state, HCD allocation, and runtime PM.

## Control Flow
Probe rejects disabled USB, missing parent devices, and missing platform data. For DT boot it imports platform data from the parent `usbhshost` device. It maps MMIO, coerces a 32-bit DMA mask, creates an HCD, sets `hcd->regs` and `ehci->caps`, stores `nports`, and gets per-port PHYs from `phys` phandles. PHY-mode ports are initialized and unsuspended before `usb_add_hcd()`. Runtime PM is enabled and the OMAP3 undocumented unsuspend workaround bit is written before adding the HCD. After root hub registration, non-PHY modes such as HSIC have their modeled PHY reset controls initialized and unsuspended. Remove removes the HCD, shuts down all present PHYs, releases the HCD, and disables runtime PM.

## Dependencies
The file depends on `linux/platform_data/usb-omap.h` for `usbhs_omap_platform_data`, port count, and port modes; USB PHY APIs; runtime PM; DMA mask helpers; platform resources; OF; and generic EHCI/HCD functions.

## Integration Points
OMAP EHCI is bound through the `"ti,ehci-omap"` OF compatible and platform driver name `ehci-omap`. It relies on a parent device to provide platform data during DT boot. The EHCI core is integrated through `ehci_init_driver(&ehci_omap_hc_driver, &ehci_omap_overrides)` and direct assignment of capability registers at the mapped base address.

## Risks
The driver assumes platform data accurately describes port count and modes; a mismatch can skip required PHY initialization or attempt nonexistent PHYs. PHY acquisition treats `-ENODEV` as optional but defers on other errors, so board descriptions must distinguish missing PHYs from unavailable providers. The runtime PM `pm_runtime_get_sync()` return value is not checked. The OMAP3 workaround writes an undocumented bit and is necessary for root-hub suspend correctness.

## Test/Build Signals
Build signals include OMAP USB host platform data, USB PHY, runtime PM, OF, and EHCI core availability. Runtime signals include successful per-port PHY acquisition or intentional `-ENODEV`, no `"failed to add hcd"` logs, root hub enumeration, and suspend/resume scenarios verifying ports are not spuriously unsuspended when `USBCMD.Run/Stop` is cleared.
