# Research: sources/linux/drivers/phy/nuvoton/phy-ma35d1-usb2.c

## Purpose
This driver manages the USB2.0 PHY on Nuvoton MA35D1-class SoCs. It exposes a generic PHY whose power-on sequence enables the PHY clock, manipulates a syscon USB PHY miscellaneous control register, and waits for the 60 MHz UTMI clock to become stable.

## Important APIs/Data Structures
`struct ma35_usb_phy` contains the PHY clock, device pointer, and SYS register regmap. Register definitions target `MA35_SYS_REG_USBPMISCR` with bits for power-on reset, suspend/operation mode, common-block power-down, and UTMI clock stable status.

The generic PHY operations are `ma35_usb_phy_power_on()` and `ma35_usb_phy_power_off()`.

## Control Flow
Probe allocates state, obtains the SYS regmap from the `nuvoton,sys` phandle, obtains the first clock from the device node, creates the generic PHY, stores private data, and registers an OF PHY provider with `of_phy_simple_xlate`.

Power-on enables the clock, checks whether the PHY is already in operation mode, and if so polls for the stable UTMI clock. If not already active or not stable, it asserts reset and suspend bits, waits briefly, moves the PHY into operation mode, and polls `PHY0DEVCKSTB`. On timeout it disables the clock and returns an error. Power-off only disables and unprepares the clock.

## Dependencies
The driver depends on generic PHY APIs, platform device support, OF, clock framework, syscon/regmap, memory allocation, and polling helpers. It matches `nuvoton,ma35d1-usb2-phy`.

## Integration Points
Hardware integration is through the SYS controller regmap referenced by `nuvoton,sys` and the clock supplied in the device node. Consumers obtain the PHY through the OF PHY provider and call generic PHY power operations.

## Risks
The driver obtains the clock with `of_clk_get()` rather than a devm clock helper, so lifetime handling deserves review if probe error paths expand. The power-off path only disables the clock and does not explicitly place the PHY back into suspend/reset, so system power assumptions depend on surrounding hardware behavior. Timeout handling only checks explicitly for `-ETIMEDOUT`, while other polling errors would return without disabling the clock.

## Test/Build Signals
Build signals include successful compilation with `CONFIG_PHY_MA35_USB`, OF, syscon, clocks, and generic PHY. Runtime signals include successful syscon and clock acquisition, PHY provider registration, stable `PHY0DEVCKSTB` after power-on, and clock disable on power-off or timeout.
