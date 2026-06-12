# Research: sources/linux/drivers/usb/host/xhci-histb.c

## Purpose

This file is the platform xHCI host-controller driver for HiSilicon STB SoCs. It wraps the generic xHCI driver with SoC-specific clock, reset, PHY-interface, DMA-mask, runtime/system PM, and platform-driver setup.

## Important APIs and data structures

- `struct xhci_hcd_histb` stores the platform device, primary HCD, controller MMIO base, four clocks, and soft reset control.
- Configuration helpers: `xhci_histb_config()`, `xhci_histb_clks_get()`, `xhci_histb_host_enable()`, and `xhci_histb_host_disable()`.
- Generic xHCI override: `xhci_histb_setup()` calls SoC configuration on the primary HCD before `xhci_gen_setup()`.
- Platform lifecycle: `xhci_histb_probe()` and `xhci_histb_remove()`.
- PM hooks: `xhci_histb_suspend()` and `xhci_histb_resume()`.
- Module entry/exit: `xhci_histb_init()` and `xhci_histb_exit()`.

## Control flow

Module initialization initializes a generic xHCI `hc_driver` with the HiSilicon reset override and registers the platform driver. Probe exits if USB is disabled, allocates private state, gets IRQ and MMIO resource, obtains required clocks and reset control, enables runtime PM, sets a 32-bit coherent DMA mask, creates the primary USB2 HCD, enables clocks and deasserts reset, obtains `struct xhci_hcd`, creates a shared USB3 HCD, applies device-property quirks, sets interrupt moderation, and registers both HCDs with the shared IRQ.

`xhci_histb_setup()` performs PHY and threshold configuration only for the primary HCD. `xhci_histb_host_enable()` enables clocks in dependency order and deasserts reset; failure unwinds already-enabled clocks. Remove marks the xHC as removing, removes shared and primary HCDs, disables wakeup, disables the host block, releases HCDs, and disables runtime PM. Suspend calls `xhci_suspend()` and disables clocks/resets when wake is not enabled; resume re-enables host resources before `xhci_resume()`.

## Dependencies

The file depends on Linux platform, OF, clock, reset, DMA-mapping, runtime PM, and USB HCD APIs. It relies on generic xHCI helpers from `xhci.h`, including `xhci_init_driver()`, `xhci_gen_setup()`, `xhci_suspend()`, `xhci_resume()`, and `hcd_to_xhci()`.

## Integration points

The OF match table binds `hisilicon,hi3798cv200-xhci`. Device tree properties such as `phys-names`, `usb2-lpm-disable`, `usb3-lpm-capable`, and `imod-interval-ns` control configuration. The driver creates primary and shared HCDs so Linux USB core sees USB2 and USB3 roothubs backed by one xHCI controller.

## Risks

Clock/reset sequencing is hardware-sensitive; missing a failure unwind can leave clocks enabled or reset deasserted. The driver sets a 32-bit DMA mask, so platforms requiring wider DMA would fail or be constrained. Runtime PM is enabled during probe but then forbidden by default, which must match platform expectations. In this snapshot, a duplicated DMA-mask comment is harmless but indicates source churn.

## Test/build signals

Build requires platform, OF, clock, reset, PM, and xHCI support. Runtime signals include successful binding on the compatible string, all four clocks acquired, soft reset deasserted, both USB2 and USB3 HCDs registered, optional stream support enabled when PSA permits, and clean suspend/resume with wake-enabled and wake-disabled cases.
