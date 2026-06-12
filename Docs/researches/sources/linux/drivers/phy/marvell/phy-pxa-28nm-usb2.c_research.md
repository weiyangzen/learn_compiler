# Research: sources/linux/drivers/phy/marvell/phy-pxa-28nm-usb2.c

## Purpose
- Implements the Marvell/PXA1928 28 nm USB2 PHY.
- Initializes PLL, analog TX/RX, digital squelch, OTG state, VBUS validity override, and shutdown paths.

## Important APIs/Data Structures
- `struct mv_usb2_phy` holds the PHY handle, platform device, register base, and clock.
- `wait_for_reg()` polls register bits with a millisecond timeout.
- `usb_ops` provides `.init`, `.power_on`, `.power_off`, and `.exit`.

## Control Flow
- Probe obtains the clock, maps MMIO, creates the PHY, stores private data, and registers the simple provider.
- Init enables the clock, programs PLL divider/current settings, powers PLL and analog TX, sets RX squelch and digital sync parameters, powers OTG, then waits for PLL/impedance calibration, RX squelch calibration, and PLL ready.
- Power-on sets control register bits that override and assert VBUS/AVALID/BVALID.
- Power-off attempts to clear those validity bits, while exit powers down PLL, analog TX, OTG, and disables the clock.

## Dependencies
- Uses generic PHY, clock framework, platform MMIO resources, OF matching, and `readl_poll_timeout()`.
- Compatible string is `marvell,pxa1928-usb-phy`.

## Integration Points
- USB controller consumers use generic PHY lifecycle callbacks.
- VBUS validity override integrates PHY state with USB OTG/controller detection.

## Risks
- The power-off expression ORs the register with a bitwise complement mask, which is unusual for clearing bits and may set unrelated bits.
- Calibration timeouts leave the clock disabled through the error path.
- Fixed reference-divider programming assumes the intended clock input.

## Test/Build Signals
- Module autoload comes from `MODULE_DEVICE_TABLE(of, ...)`.
- Runtime validation includes no "calibrate not done" or "PLL_READY not set" warnings and successful USB2 operation.
