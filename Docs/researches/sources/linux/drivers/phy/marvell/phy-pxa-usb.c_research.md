# Research: sources/linux/drivers/phy/marvell/phy-pxa-usb.c

## Purpose
- Provides the older Marvell PXA/MMP UTMI USB PHY driver for MMP2, PXA910, and PXA168 compatible variants.
- Programs UTMI power, PLL, TX, RX, calibration, and variant-specific OTG/IVREF behavior.

## Important APIs/Data Structures
- `enum pxa_usb_phy_version` selects MMP2, PXA910, or PXA168 behavior.
- `struct pxa_usb_phy` stores the PHY handle, register base, and version.
- `u2o_get()`, `u2o_set()`, `u2o_clear()`, and `u2o_write()` provide relaxed MMIO helpers with readback flushing.
- `pxa_usb_phy_ops` exposes `.init` and `.exit`.

## Control Flow
- Probe selects the version from OF match data, maps MMIO, creates a single PHY, registers a simple provider, and creates legacy PHY lookups when no OF node exists.
- Init powers PLL and PHY, applies PXA910 input delay/reference settings when needed, configures PLL, TX, and RX fields, applies a PXA168 IVREF workaround, toggles VCO and RCAL calibration bits, polls PLL ready for up to 100 ms, and enables PXA168 OTG extension.
- Exit disables PXA168 OTG extension and clears RX/TX buffer, USB clock, PHY power, and PLL power bits.

## Dependencies
- Uses generic PHY, OF match tables, platform MMIO, delay helpers, and optional non-DT lookup registration.
- Includes `dt-bindings/phy/phy.h` but this file does not define custom xlate handling.

## Integration Points
- DT consumers use `of_phy_simple_xlate`; legacy platform consumers can find `"usb"` PHY lookups for `mv-udc`, `pxa-u2oehci`, and `mv-otg`.
- Variant compatible strings are `marvell,mmp2-usb-phy`, `marvell,pxa910-usb-phy`, and `marvell,pxa168-usb-phy`.

## Risks
- PLL ready timeout only warns and still returns success, so downstream failures may be delayed.
- Calibration timings and tuning values are fixed.
- Version-specific behavior is selected through pointer-cast OF data.

## Test/Build Signals
- `MODULE_DEVICE_TABLE(of, ...)` supports module autoload.
- Runtime validation is successful init without calibration warnings and USB controller operation for both DT and legacy lookup consumers.
