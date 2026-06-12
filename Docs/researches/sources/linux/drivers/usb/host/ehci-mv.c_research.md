# Research: sources/linux/drivers/usb/host/ehci-mv.c

## Purpose
`ehci-mv.c` is the Marvell/PXA EHCI platform glue driver. It adapts the generic EHCI host-controller core to Marvell U2O/U2 EHCI blocks, including register-window discovery, clock and PHY enablement, optional OTG host registration, optional platform VBUS control, and HSIC-specific port setup.

## Important APIs/Data Structures
- `struct ehci_hcd_mv` is the EHCI private extension allocated through `ehci_driver_overrides.extra_priv_size`; it stores mode, register bases, USB OTG PHY, generic PHY, clock, and `set_vbus` callback.
- `mv_ehci_enable()` and `mv_ehci_disable()` sequence `clk_prepare_enable()`/`clk_disable_unprepare()` with `phy_init()`/`phy_exit()`.
- `mv_ehci_reset()` sets `hcd->has_tt`, calls `ehci_setup()`, and toggles `PORT_TEST_FORCE` for HSIC PHY mode.
- `mv_ehci_probe()` creates the HCD, maps resources, derives capability/operational register addresses from `U2x_CAPREGS_OFFSET` plus `CAPLENGTH_MASK`, gets IRQs, and either registers with OTG or calls `usb_add_hcd()`.
- `ehci_mv_dt_ids`, `ehci_id_table`, and `ehci_mv_driver` bind OF and legacy platform devices.

## Control Flow
Module init checks `usb_disabled()`, initializes `ehci_platform_hc_driver` with `platform_overrides`, then registers the platform driver. Probe creates a USB HCD, records platform data defaults, acquires optional PHY and mandatory clock, maps the controller resource, powers the block, computes `cap_regs` and `op_regs`, assigns `hcd->regs` and `ehci->caps`, and then branches on host versus OTG mode. Host mode enables VBUS, adds the HCD, and enables wakeup; OTG mode registers the HCD as the OTG host and disables the block until OTG activates it. Remove reverses host/OTG registration, VBUS, clock/PHY state, and HCD allocation.

## Dependencies
The file depends on the USB HCD core (`usb_create_hcd`, `usb_add_hcd`, `usb_remove_hcd`), EHCI core (`ehci_init_driver`, `ehci_setup`, `ehci_readl`, `ehci_writel`), platform resources, common clock, generic PHY, USB PHY/OTG APIs, OF USB helpers, and `linux/platform_data/mv_usb.h` for `MV_USB_MODE_HOST`, `MV_USB_MODE_OTG`, and platform VBUS hooks.

## Integration Points
The driver plugs into the generic EHCI core via `ehci_driver_overrides.reset = mv_ehci_reset` and private storage behind `hcd_to_ehci(hcd)->priv`. It integrates with device tree through `"marvell,pxau2o-ehci"`, with legacy platform IDs `"pxa-u2oehci"` and `"pxa-sph"`, with OTG through `otg_set_host()`, and with HSIC boards through `of_usb_get_phy_mode()`.

## Risks
Register layout assumptions are Marvell-specific: capability registers are assumed at base + `0x100`, and operational registers are derived from the caplength byte. OTG mode deliberately disables clock/PHY after registration, so later OTG activation must own power sequencing. Error unwinding must preserve VBUS and clock/PHY ordering; failures after `set_vbus(1)` correctly clear VBUS but only in host mode. HSIC setup writes reserved-looking port bits, so applying HSIC matching to the wrong hardware could corrupt port state.

## Test/Build Signals
Useful build signals are successful compilation with Marvell/PXA EHCI, generic PHY, USB PHY, OF USB, and platform data headers enabled. Runtime signals include probe log `"successful find EHCI device..."`, successful `usb_add_hcd()`, wakeup enablement, and correct teardown through `usb_remove_hcd()` or OTG `otg_set_host(..., NULL)`. HSIC boards should be tested for stable connect after the forced port-test toggle and reserved-bit HSIC enable writes.
