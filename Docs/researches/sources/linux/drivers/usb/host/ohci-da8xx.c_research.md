# Research: sources/linux/drivers/usb/host/ohci-da8xx.c

## Purpose

`ohci-da8xx.c` is the TI DA8xx/OMAP-L1x platform glue driver for the generic OHCI USB host core. It manages the USB 1.1 clock and PHY, optional VBUS regulator, optional overcurrent GPIO or regulator overcurrent notifications, customizes root-hub power and overcurrent behavior for a single exposed port, and provides platform suspend/resume hooks.

## Important APIs and Data Structures

- `struct da8xx_ohci_hcd` is the OHCI private extension. It stores the owning `usb_hcd`, USB 1.1 clock, USB PHY, optional VBUS regulator, regulator notifier block, and optional overcurrent GPIO.
- `ohci_da8xx_hc_driver` is initialized with `ohci_init_driver()` and the `da8xx_overrides` table. The driver later stores the original hub callbacks and replaces them with DA8xx-specific wrappers.
- `ohci_da8xx_enable()` and `ohci_da8xx_disable()` sequence clock enable, `phy_init()`, `phy_power_on()`, `phy_power_off()`, `phy_exit()`, and clock disable.
- `ohci_da8xx_set_power()`, `ohci_da8xx_get_power()`, and `ohci_da8xx_get_oci()` abstract VBUS and overcurrent state through regulator and GPIO APIs.
- `ocic_mask` is a global volatile bitmask for root-hub overcurrent indicator change reporting. The code only uses bit 1 because the DA8xx root hub is exposed as one USB port even though the hardware root hub register reports two.
- `ohci_da8xx_reset()` is the OHCI reset override. It enables platform hardware, forces `ohci->num_ports = 1`, calls `ohci_setup()`, and patches root-hub descriptor bits in `roothub.a`.

## Control Flow

Module initialization in `ohci_da8xx_init()` initializes the generic OHCI driver with reset and private-size overrides, saves the original hub callbacks, replaces `.hub_status_data` and `.hub_control`, and registers the platform driver.

Probe in `ohci_da8xx_probe()` allocates an HCD, initializes private data, gets the unnamed USB 1.1 clock, gets the `"usb-phy"` PHY, optionally gets the `"vbus"` regulator, optionally gets the `"oc"` GPIO, registers a threaded IRQ for GPIO overcurrent, maps the MMIO resource, obtains the HCD IRQ, registers the HCD through `usb_add_hcd()`, enables wakeup, and registers a regulator overcurrent notifier when no overcurrent GPIO exists.

Reset is invoked by the generic OHCI start path through the override. `ohci_da8xx_reset()` enables clocks/PHY, sets one root-hub port, calls `ohci_setup()`, then modifies root-hub A register flags to reflect software-controlled power switching and per-port overcurrent if the regulator/GPIO capabilities exist.

Root-hub status flow starts with the original OHCI hub status data and ORs in bit 1 if `ocic_mask` indicates overcurrent change. `ohci_da8xx_hub_control()` overrides port 1 `GetPortStatus`, `SetPortFeature(POWER)`, `ClearPortFeature(POWER)`, and `ClearPortFeature(C_OVER_CURRENT)`. Other requests fall back to the original OHCI hub control function.

Overcurrent can arrive in two ways. A regulator event calls `ohci_da8xx_regulator_event()`, sets `ocic_mask`, and disables power. A GPIO IRQ thread calls `ohci_da8xx_oc_thread()`, and if the GPIO is asserted and a VBUS regulator exists, disables the regulator.

Suspend calls `ohci_suspend()`, disables platform clock/PHY resources, and marks the HCD suspended. Resume re-enables resources and calls `ohci_resume()`.

Remove unregisters and releases the HCD; shutdown uses `usb_hcd_platform_shutdown`.

## Dependencies

This file depends on generic OHCI core APIs through `ohci.h`, including `ohci_init_driver()`, `ohci_setup()`, `ohci_suspend()`, `ohci_resume()`, root-hub helpers, and register accessors. It also depends on Linux clock, PHY, regulator, GPIO descriptor, IRQ, OF, platform device, USB HCD, jiffies, and unaligned access APIs.

The optional device-tree match is `compatible = "ti,da830-ohci"`. Runtime resources expected by probe include an MMIO resource, a platform IRQ, a clock, a `"usb-phy"` PHY, optional `"vbus"` regulator, and optional `"oc"` GPIO.

## Integration Points

- Platform driver name is `ohci-da8xx`; module alias is `platform:ohci-da8xx`.
- The generic OHCI HCD owns most scheduling and transfer behavior; this glue file owns hardware enablement and root-hub quirks.
- VBUS power integrates with regulator framework when a `"vbus"` regulator is present.
- Overcurrent integrates either through a GPIO IRQ or through regulator error flags/events.
- Wakeup is enabled on the controller after successful HCD registration.
- The root-hub descriptor is patched at reset time so generic hub requests advertise the board-specific power and overcurrent capabilities.

## Risks

- `ocic_mask` is global rather than per-controller. If multiple DA8xx OHCI instances were ever possible, overcurrent change state would be shared incorrectly.
- The GPIO overcurrent IRQ disables the regulator but does not itself set `ocic_mask`; visible hub change reporting for GPIO-only overcurrent relies on `GetPortStatus` polling of current OCI state rather than a change bit unless another path sets it.
- Probe registers the regulator notifier after `usb_add_hcd()`. If notifier registration fails, the code removes the HCD, but the HCD was briefly visible.
- `ohci_da8xx_get_oci()` can return a negative regulator error code. `GetPortStatus` only treats values greater than zero as active OCI, so read errors are silently reported as no overcurrent.
- The root hub is forced to one port despite hardware reporting two. Any board exposing a different topology would need a different glue behavior.
- Suspend/resume assumes `ohci_da8xx_enable()` can fully restore hardware state before `ohci_resume()`.

## Test and Build Signals

- Build signals: successful link against OHCI core, PHY, regulator, GPIO, OF, and platform APIs. `CONFIG_PM` controls suspend/resume members.
- Probe signals: clock and PHY acquisition, optional regulator/GPIO handling, resource mapping, IRQ acquisition, `usb_add_hcd()` success, and notifier registration when applicable.
- Runtime signals: root hub reports one port, hub descriptor reflects per-port power/overcurrent when VBUS or OCI exists, `SetPortFeature(POWER)` toggles the VBUS regulator, overcurrent regulator events disable power and set `C_OVER_CURRENT`, and GPIO overcurrent disables VBUS.
- PM signals: suspend should call `ohci_suspend()` then disable PHY/clock; resume should re-enable PHY/clock and complete `ohci_resume()` without losing basic enumeration.
