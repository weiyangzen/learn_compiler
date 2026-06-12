# Research: sources/linux/drivers/phy/marvell/phy-berlin-usb.c

## Purpose
- Provides a Marvell Berlin USB PHY driver that resets and programs USB2 PLL, analog, RX, and TX tuning registers.
- Supports Berlin2 and Berlin2CD/Q variants by selecting different PLL divider constants from OF match data.

## Important APIs/Data Structures
- `struct phy_berlin_usb_priv` stores the mapped register base, reset control, and selected PLL divider value.
- `phy_berlin_pll_dividers[]` contains the variant-specific reference and feedback divider programming.
- `phy_berlin_usb_power_on()` is the only PHY operation and performs the full reset and register setup sequence.
- `phy_berlin_usb_of_match[]` maps compatible strings to divider entries.

## Control Flow
- Probe allocates private data, maps the first MMIO resource, obtains the reset control, reads match data, creates one generic PHY, and registers an `of_phy_simple_xlate` provider.
- Power-on resets the PHY, writes the selected PLL divider, enables stable-clock/register PLL control bits, configures analog and receiver thresholds, programs transmitter voltage/amplitude/calibration fields, and sets slew/driver masks.
- There is no explicit power-off path; consumers rely on reset or later power-on programming to reestablish the state.

## Dependencies
- Uses reset framework, generic PHY framework, OF match data via `device_get_match_data()`, platform resources, and raw MMIO.
- Includes `linux/property.h` for firmware-node match data access.

## Integration Points
- USB controller DT nodes reference the PHY through the provider.
- Reset controller integration is required because the power-on sequence begins with `reset_control_reset()`.

## Risks
- `device_get_match_data()` is cast and dereferenced as a `u32 *`, so missing match data would be fatal.
- No PLL lock polling or power-off callback is present, making failures visible only through downstream USB behavior.
- The tuning values are fixed and variant selection is limited to the two divider entries.

## Test/Build Signals
- `MODULE_DEVICE_TABLE(of, ...)` covers `marvell,berlin2-usb-phy` and `marvell,berlin2cd-usb-phy`.
- Build coverage comes from compiling the platform driver; runtime coverage is USB enumeration after reset and power-on.
