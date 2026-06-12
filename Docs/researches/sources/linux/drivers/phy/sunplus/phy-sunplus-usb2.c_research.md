# Research: sources/linux/drivers/phy/sunplus/phy-sunplus-usb2.c

## Purpose
This file implements the Sunplus SP7021 USB2 PHY driver. It programs UPHY and MOON4 register blocks for USB certification settings, disconnect-voltage trimming, charger behavior, clock/reset setup, and PLL power cycling.

## Important APIs/Data Structures
`struct sp_usbphy` stores device, named memory resources, reset, clock, mapped PHY and MOON4 registers, and disconnect-voltage OTP offset. `sp_uphy_ops` exposes `.init`, `.power_on`, `.power_off`, and `.exit`. `update_disc_vol()` reads optional NVMEM cell `disc_vol` and writes `CONFIG7`.

## Control Flow
Probe maps named `phy` and `moon4` resources, gets clock/reset, reads optional `sunplus,disc-vol-addr-off`, creates the PHY, and registers a simple provider. Init enables the clock, deasserts reset, writes default MOON4 values, updates disconnect voltage from OTP or default, applies PHY tuning/charger/chirp settings, and returns. Power-on cycles the PLL power-off bit twice, then releases override; power-off forces PLL power off and releases override. Exit asserts reset and disables the clock.

## Dependencies
The driver uses clk, reset, NVMEM consumer, platform resources, relaxed MMIO, delays, and generic PHY APIs.

## Integration Points
The compatible is `sunplus,sp7021-usb2-phy`. Device tree must provide named memory resources `phy` and `moon4`; optional NVMEM supplies disconnect-voltage calibration.

## Risks
If `nvmem_cell_get()` fails with non-defer, the code still calls `nvmem_cell_read()` on the error pointer path, which is fragile. The init path returns directly on `update_disc_vol()` failure without unwinding clock/reset state. PLL power sequencing uses fixed millisecond delays.

## Test/Build Signals
Build is controlled by `CONFIG_PHY_SUNPLUS_USB`. Runtime signals include successful mapping of both resources, OTP/default disconnect-voltage programming, USB2 enumeration, and clean clock/reset balance across init/exit.
