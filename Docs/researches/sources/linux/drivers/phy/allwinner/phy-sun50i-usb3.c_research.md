# Research: sources/linux/drivers/phy/allwinner/phy-sun50i-usb3.c

## Purpose

This file implements the Allwinner H6 USB3 PHY driver. It provides a simple generic PHY provider that enables the PHY clock/reset and programs USB3 PIPE, VBUS, spread-spectrum, reference, and tuning registers during init.

## Important APIs/Data Structures

- `struct sun50i_usb3_phy` stores the generic `struct phy`, MMIO base, reset control, and clock.
- `sun50i_usb3_phy_open()` performs the hardware register programming sequence.
- `sun50i_usb3_phy_ops` exposes `.init` and `.exit` to the generic PHY core.

## Control Flow

- `sun50i_usb3_phy_probe()` allocates state, gets the unnamed clock and reset, maps MMIO resource 0, creates the PHY, attaches driver data, and registers `of_phy_simple_xlate`.
- `sun50i_usb3_phy_init()` enables the clock, deasserts reset, then calls `sun50i_usb3_phy_open()`.
- `sun50i_usb3_phy_exit()` asserts reset and disables the clock.
- Register programming enables external VBUS, SSC/reference support, PIPE clock, forced VBUS, and PHY tune values derived from the vendor BSP.

## Dependencies

- Generic PHY framework, platform device, OF matching, MMIO, reset controller, and clock framework.
- Device tree compatible `allwinner,sun50i-h6-usb3-phy`.

## Integration Points

- USB controller drivers consume this PHY through a simple OF PHY phandle.
- Kconfig/Makefile entry `PHY_SUN50I_USB3` builds this driver.
- The PHY provider lifecycle is entirely managed through generic PHY init/exit callbacks.

## Risks

- The tuning values are hardware-specific magic numbers; changing them without board validation can break signal quality.
- There is no runtime power-on/off callback, so consumers rely on init/exit for all hardware sequencing.
- Clock/reset acquisition uses unnamed resources, requiring device tree bindings to match that expectation.

## Test/Build Signals

- Build signal is successful compilation with `PHY_SUN50I_USB3`.
- Runtime signal is successful PHY provider registration for the H6 compatible.
- USB3 link training and high-speed device enumeration are the key functional tests.
- Probe deferral on missing clocks/resets should resolve cleanly once providers appear.
