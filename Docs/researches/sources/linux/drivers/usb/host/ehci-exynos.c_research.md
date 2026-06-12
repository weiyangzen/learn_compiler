# Research: sources/linux/drivers/usb/host/ehci-exynos.c

## Purpose
This file is the Samsung Exynos EHCI platform driver. It binds Exynos EHCI device-tree nodes, handles clocks, VBUS GPIO, PHY discovery/power, DMA-burst tuning, and delegates host-controller protocol behavior to the generic EHCI core.

## Important APIs and Data Structures
- `struct exynos_ehci_hcd` stores the `usbhost` clock, original OF node, up to three PHY handles, and whether legacy PHY bindings are in use.
- `exynos_ehci_hc_driver` is initialized by `ehci_init_driver()` with extra private data.
- `exynos_ehci_get_phy()` supports both modern `phys` phandles and older child-node PHY bindings.
- `exynos_ehci_phy_enable()` and `exynos_ehci_phy_disable()` power all PHY slots.
- `EHCI_INSNREG00_ENABLE_DMA_BURST` configures Exynos-specific DMA burst behavior.

## Control Flow
- Probe coerces a 32-bit DMA mask, requests an optional VBUS GPIO, creates the HCD, discovers PHYs, enables the `usbhost` clock, maps registers, gets IRQ, powers PHYs, assigns `ehci->caps`, handles legacy OF-node hiding, writes DMA-burst tuning, and calls `usb_add_hcd()`.
- If legacy PHY subnodes were used, the driver temporarily clears `pdev->dev.of_node` before adding the HCD to avoid treating PHY child nodes as USB device children.
- Remove restores the original OF node, removes the HCD, powers PHYs off, and releases the HCD.
- Suspend calls generic `ehci_suspend()`, powers PHYs off, and disables the clock.
- Resume re-enables the clock, powers PHYs on, reapplies DMA-burst tuning, and calls `ehci_resume()`.

## Dependencies
- Depends on Linux clock, DMA, GPIO descriptor, generic PHY, platform device, USB HCD, and OF helpers.
- Device-tree match is `samsung,exynos4210-ehci`.
- Includes `ehci.h` for shared EHCI structures and operations.

## Integration Points
- Built by the host Makefile through `CONFIG_USB_EHCI_EXYNOS`.
- The generic USB HCD layer consumes the copied EHCI `hc_driver` after `usb_add_hcd()`.
- PHY integration uses the generic PHY framework rather than legacy USB PHY APIs.
- VBUS control is modeled as an optional GPIO named `samsung,vbus`.

## Risks
- `PHY_NUMBER` is fixed at three; a DT with more PHY phandles would overflow the array if not constrained by binding or platform validation.
- Legacy OF-node suppression is subtle and must be restored on all remove/error paths after `usb_add_hcd()` failure.
- PHY power-on failure unwinds previously powered PHYs, but missing optional PHYs must be tolerated by `phy_power_on()` semantics.
- DMA-burst tuning must be restored after resume or throughput/compatibility can regress.
- Clock lifetime is managed with devm enable at probe and explicit disable on suspend; changes should avoid double disable.

## Test and Build Signals
- Compile coverage comes from `CONFIG_USB_EHCI_EXYNOS`.
- Probe should succeed for modern `phys` bindings and legacy child-node bindings.
- PM tests should verify clock/PHY sequencing across suspend and resume with attached devices.
- Runtime signals include VBUS assertion, successful USB enumeration, and stable operation after reapplying DMA-burst settings.
