# Research: sources/linux/drivers/phy/marvell/phy-mmp3-usb.c

## Purpose
- Programs the Marvell MMP3 USB2 PHY for PLL, transmitter, receiver, analog, and OTG operation.
- Handles MMP3 A0 and B0 silicon revisions with different PLL divider field layouts.

## Important APIs/Data Structures
- `struct mmp3_usb_phy` stores the generic PHY handle and mapped register base.
- `u2o_get()`, `u2o_set()`, and `u2o_clear()` wrap relaxed read-modify-write access and flush each write with a readback.
- `mmp3_usb_phy_init()` programs revision-specific PLL fields and common analog/TX/RX/OTG fields.
- `mmp3_usb_phy_calibrate()` drives VCO and impedance calibration timing and polls `USB2_PLL_READY_MASK_MMP3`.

## Control Flow
- Probe maps MMIO, creates a single PHY with init and calibrate ops, stores private data, and registers a simple OF PHY provider.
- Init checks `cpu_is_mmp3_a0()` or `cpu_is_mmp3_b0()`, writes the matching reference and feedback divider fields, then configures PLL current/KVCO/calibration, TX impedance and amplitude, RX squelch threshold, analog power, and OTG power.
- Calibrate waits fixed microsecond intervals, toggles VCO and RCAL start bits, then polls for PLL ready for up to about 100 ms.

## Dependencies
- Depends on MMP CPU revision helpers from `linux/soc/mmp/cputype.h`.
- Uses delays, generic PHY callbacks, platform MMIO resources, OF matching, and module autoloading.

## Integration Points
- USB consumers call `phy_init()` and optionally `phy_calibrate()` through the generic PHY framework.
- Compatible string `marvell,mmp3-usb-phy` selects this driver.

## Risks
- Unsupported silicon revisions return `-ENODEV`.
- Calibration uses fixed delays and a polling loop; bad clocks or hardware state produce `-ETIMEDOUT`.
- No power-off or exit callback reverses the initialized state.

## Test/Build Signals
- Build signal is successful compilation of the module and OF table.
- Runtime signals include absence of "unsupported silicon revision" and "PLL_READY not set" messages, followed by USB2 operation.
