# Research: sources/linux/drivers/phy/allwinner/phy-sun4i-usb.c

## Purpose

This file implements the Allwinner sun4i/sunxi USB PHY provider for USB2 PHY blocks across many Allwinner SoCs. It manages multiple PHY instances, OTG ID/VBUS detection, extcon state, optional VBUS regulators, passby mode, HSIC quirks, and SoC-specific PHY tuning.

## Important APIs/Data Structures

- `struct sun4i_usb_phy_cfg` captures SoC variant quirks: HSIC index, disconnect threshold, PHYCTL offset, clock layout, dual routing, SIDDQ behavior, polling needs, and missing PHYs.
- `struct sun4i_usb_phy_data` is the provider-level state: base registers, config, dr_mode, register lock, PHY array, extcon, GPIO/power-supply detection state, IRQs, and delayed work.
- Nested `struct sun4i_usb_phy` stores each PHY's `struct phy`, PMU MMIO, regulator, reset, clocks, regulator state, and index.
- Exported API `sun4i_usb_phy_set_squelch_detect()` lets other code alter squelch detection tuning.

## Control Flow

- `sun4i_usb_phy_probe()` reads match data, maps the shared PHY control resource, acquires detection GPIOs and optional VBUS power supply, registers extcon, creates per-index PHYs, requests ID/VBUS IRQs, registers a power-supply notifier, and registers an OF PHY provider with custom xlate.
- `sun4i_usb_phy_init()` enables clocks, deasserts reset, handles PHY2 SIDDQ helper requirements, clears PMU control bits, applies calibration/tuning, enables passby mode, and starts OTG detection for PHY0.
- `sun4i_usb_phy_exit()` disables PHY0 pullups/SIDDQ state, undoes helper PHY2 state, disables passby, asserts reset, and disables clocks.
- Power-on/off manages optional VBUS regulators and schedules detection rescans when regulator state affects VBUS reporting.
- Detection work samples ID and VBUS from GPIOs or power supply, forces ISCR state, updates extcon USB/USB_HOST, reroutes dual-route PHY0, and reschedules polling when needed.

## Dependencies

- Generic PHY framework, extcon, GPIO descriptors, IRQ, clocks, resets, regulators, power supply notifiers, USB device-tree helpers, workqueues, spinlocks, and MMIO accessors.
- Device tree resources and clock/reset names such as `phy_ctrl`, `usbN_reset`, `usbN_vbus`, `usb_phy`, `usbN_phy`, `pmuN_clk`, and `pmuN`.
- Many OF compatibles map to `sun4i_usb_phy_cfg` variants.

## Integration Points

- USB host/device/MUSB/EHCI/OHCI consumers obtain PHYs through the OF PHY provider and index argument.
- Extcon reports USB host and peripheral cable state for OTG users.
- Optional regulators drive VBUS for host mode, while external VBUS detection prevents unsafe self-powering.
- Device tree `dr_mode` and runtime `.set_mode` calls influence ID forcing and routing.

## Risks

- PHY0 OTG state combines GPIO IRQs, polling, power-supply notifications, regulator state, and forced ISCR bits; ordering mistakes can cause wrong host/device role.
- Some SoCs require PHY2 SIDDQ side effects for other PHYs, so cleanup must mirror init even when failures occur.
- The PHY control serial write path is protected by a spinlock because multiple PHYs share PHYCTL access.
- VBUS timing is constrained; detection work delays are chosen to report VBUS within USB OTG expectations.

## Test/Build Signals

- Build signal requires Allwinner PHY config dependencies: extcon, power supply, reset, USB support, and generic PHY.
- Runtime signal is successful binding to an Allwinner USB PHY compatible and registration of indexed PHYs.
- USB role-switch smoke tests should verify ID/VBUS extcon changes, regulator enable/disable, and dual-route PHY0 behavior.
- Suspend/remove testing should confirm delayed work, IRQs, and power-supply notifier cleanup.
