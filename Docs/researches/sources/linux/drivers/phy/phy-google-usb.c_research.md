# Research: sources/linux/drivers/phy/phy-google-usb.c

## Purpose
This file implements a Google USB2 PHY provider with Type-C orientation awareness. It programs USB configuration CSR fields, controls USB2 clocks/resets, exposes a generic PHY instance, and updates VBUS-valid state based on Type-C switch orientation.

## Important APIs/Data Structures
`struct google_usb_phy` stores device state, syscon regmap, USB2 config offset, MMIO base, PHY instances, mutex, Type-C switch, and current orientation. `struct google_usb_phy_instance` stores per-PHY clock/reset bulk arrays and the `struct phy`. PHY ops are `google_usb2_phy_init()` and `google_usb2_phy_exit()`. The Type-C callback is `google_usb_set_orientation()`.

## Control Flow
Probe resolves the `google,usb-cfg-csr` syscon phandle with an offset argument, maps the `usbdp_top` resource, allocates one USB2 instance, creates the PHY, fetches two clocks and two resets, registers an OF PHY provider, enables runtime PM, and registers a Type-C switch. PHY init clears bypass/reference fields, programs PLL feedback divider, sets VBUS valid according to orientation, enables clocks, deasserts resets, then sets `PHY_ENABLE`. Exit clears `PHY_ENABLE`, asserts resets, and disables clocks. Orientation changes update stored orientation and, if runtime-active, update VBUS-valid under the mutex.

## Dependencies
The driver depends on platform devices, regmap/syscon, MMIO, clock/reset bulk APIs, Type-C switch APIs, runtime PM, mutex cleanup helpers, and the generic PHY framework.

## Integration Points
Device tree consumers select PHY index `0` through `google_usb_phy_xlate()`. Type-C mux/switch infrastructure calls the orientation setter, while USB controller consumers drive generic PHY init/exit.

## Risks
Register operations assume the syscon offset argument and named resource match the hardware layout. Orientation updates are skipped while runtime-suspended, so init must reapply VBUS state. The driver only supports one PHY index, and invalid phandle arguments return `-ENODEV`.

## Test/Build Signals
Build signal is availability of Type-C, regmap, clock, reset, and generic PHY APIs. Runtime signals are successful probe on `google,lga-usb-phy`, registered Type-C switch, PHY provider registration, and USB2 PHY enable/disable sequencing without clock/reset errors.
