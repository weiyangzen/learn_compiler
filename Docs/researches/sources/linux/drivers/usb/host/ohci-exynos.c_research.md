# Research: sources/linux/drivers/usb/host/ohci-exynos.c

## Purpose

`ohci-exynos.c` is the Samsung S5P/Exynos platform glue driver for the generic OHCI USB host core. It handles device-tree PHY discovery, legacy PHY subnode compatibility, USB host clock management, HCD allocation/registration, controller shutdown, and suspend/resume sequencing around the generic OHCI implementation.

## Important APIs and Data Structures

- `struct exynos_ohci_hcd` is the OHCI private extension. It stores the USB host clock, saved device-tree node pointer, up to three PHY handles, and a flag indicating legacy PHY binding use.
- `PHY_NUMBER` is fixed at 3, setting the maximum number of PHY handles stored in the private structure.
- `exynos_ohci_get_phy()` first tries generic `"phys"` phandle parsing with `of_count_phandle_with_args()` and `devm_of_phy_get_by_index()`. If no generic PHY phandles exist, it walks available child nodes, reads each child `reg`, and gets an optional legacy PHY.
- `exynos_ohci_phy_enable()` powers on all stored PHYs and rolls back already-enabled PHYs if a later power-on fails.
- `exynos_ohci_phy_disable()` powers off all stored PHYs.
- `exynos_ohci_hc_driver` is initialized by `ohci_init_driver()` with `exynos_overrides`, which only provides extra private data size.
- `exynos_ohci_pm_ops` connects system suspend and resume to Exynos-specific clock/PHY sequencing plus generic `ohci_suspend()`/`ohci_resume()`.

## Control Flow

Module initialization in `ohci_exynos_init()` checks `usb_disabled()`, initializes the generic OHCI driver with Exynos private data, and registers the platform driver.

Probe in `exynos_ohci_probe()` coerces a 32-bit DMA mask, allocates an HCD, parses PHYs, enables the `"usbhost"` clock through `devm_clk_get_enabled()`, maps the MMIO resource, gets the IRQ, stores the HCD in platform driver data, powers on PHYs, applies a legacy-binding workaround by temporarily setting `pdev->dev.of_node = NULL`, registers the HCD with `usb_add_hcd()`, and enables wakeup.

The legacy-binding workaround stores the original OF node in `exynos_ohci->of_node`. When legacy PHY child nodes are present, clearing `pdev->dev.of_node` avoids conflicts between old Exynos OHCI port subnodes and generic USB device bindings during HCD registration. Remove restores the saved node before removing the HCD.

Shutdown calls the HCD driver's shutdown hook if present. Remove restores `of_node`, unregisters the HCD, powers off PHYs, and releases the HCD.

Suspend calls `ohci_suspend()` with the current wakeup policy, powers off PHYs, and disables the clock. Resume enables the clock, powers PHYs back on, and calls `ohci_resume()`.

## Dependencies

This file depends on the generic OHCI core through `ohci.h`, `ohci_init_driver()`, `ohci_suspend()`, and `ohci_resume()`. It also depends on Linux platform, OF, PHY, clock, DMA mask, MMIO resource, module, and USB HCD APIs.

The device-tree match is `compatible = "samsung,exynos4210-ohci"`. Probe expects an MMIO resource, IRQ, `"usbhost"` clock, and either generic PHY phandles or legacy child-node PHY descriptions.

## Integration Points

- Platform driver name and module alias are `exynos-ohci`.
- Generic OHCI handles transfer scheduling; this file supplies platform resource setup and PM sequencing.
- PHY integration supports both modern generic PHY bindings and legacy Exynos child-node bindings.
- Device wakeup is enabled after successful HCD registration, and suspend passes `device_may_wakeup()` to the generic OHCI suspend path.
- The device-tree node workaround directly affects how the USB core sees child nodes during `usb_add_hcd()`.

## Risks

- `exynos_ohci_get_phy()` does not bound generic `num_phys` against `PHY_NUMBER` before assigning `exynos_ohci->phy[phy_number]`; a malformed or unexpected device tree with more than three `phys` entries could write past the fixed array.
- `exynos_ohci_phy_enable()` and disable loop over all three PHY slots. The PHY API must tolerate NULL optional PHY handles for unused entries.
- Resume calls `clk_prepare_enable()` but does not check its return value, so a clock-enable failure would be ignored before PHY power-on.
- The legacy workaround mutates `pdev->dev.of_node`; all failure and remove paths must restore it once it has been cleared. The current `fail_add_hcd` path restores it after `usb_add_hcd()` failure.
- Suspend powers off PHYs after `ohci_suspend()`. Any wakeup scenario requiring PHY power would need hardware-specific validation.

## Test and Build Signals

- Build signals: compile with OHCI core, Exynos/Samsung platform support, common clock framework, generic PHY, OF, and PM support as configured.
- Probe signals: successful DMA mask coercion, HCD allocation, PHY parsing, `"usbhost"` clock enable, MMIO map, IRQ retrieval, PHY power-on, and `usb_add_hcd()`.
- Device-tree compatibility signals: both generic `phys` bindings and legacy child-node PHY bindings should probe; invalid legacy `reg` values should fail cleanly.
- Runtime signals: root hub appears after probe, device enumeration works, remove restores OF node and powers off PHYs, and shutdown delegates to the HCD shutdown hook.
- PM signals: suspend disables PHY/clock after generic OHCI suspend, resume re-enables them and calls `ohci_resume()` without enumeration regressions.
