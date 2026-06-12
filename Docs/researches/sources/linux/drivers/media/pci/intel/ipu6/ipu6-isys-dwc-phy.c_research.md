# Research: sources/linux/drivers/media/pci/intel/ipu6/ipu6-isys-dwc-phy.c

## Purpose
This file implements power and configuration control for DesignWare D-PHY instances used by some IPU6 ISYS variants. It programs frequency ranges, test-interface registers, aggregation mode, calibration overrides, and reset/power sequencing.

## Important APIs/data structures
The public API is `ipu6_isys_dwc_phy_set_power()`. Internal helpers read/write DWC PHY registers, access the DWC test interface, configure masked fields, power up and poll the PHY FSM, select HS frequency range from the `freqranges[]` table, configure DDL/termination settings, set aggregation between master/slave PHYs, and reset PHYs. `struct dwc_dphy_freq_range` maps Mbps ranges to hsfreq and oscillator target values.

## Control flow
On power-up, the function validates port/lane configuration, obtains link frequency from the CSI2 subdevice, converts it to Mbps, maps port to primary/secondary PHY IDs, and either configures a single PHY or two aggregated PHYs for 4-lane even ports. Configuration resets the PHY, selects hsfreq range, optionally forces termination calibration from a cached value, programs DDL target and config clock range, applies sub-1.5Gbps deskew polarity, and enables DFT controls before powering up. Power-up releases reset/shutdown, polls for idle/ULP FSM state, clears force-rx bits, and caches termcal from PHY E when available. Power-down resets the active PHY or both aggregated PHYs.

## Dependencies
It depends on Linux bitfield/bits, delays, device logging, iopoll/read_poll_timeout, math64, local IPU6 bus, ISYS state, and platform CSI2 register definitions. It calls `ipu6_isys_csi2_get_link_freq()`.

## Integration points
`ipu6-isys-csi2.c` invokes this through `isys->phy_set_power`. It uses parent buttress reference clock for cfgclk range and stores calibration in `isys->phy_termcal_val` for reuse.

## Risks
The frequency table must cover all sensor link frequencies; otherwise power-up fails with `-EINVAL`. Four-lane mode is only valid on even ports, and aggregation register programming is order-sensitive. The DWC test interface has long timeouts and silent write-mask failures if reads time out. Cached termination calibration from a specific PHY is reused globally.

## Test/build signals
Build signals are successful compilation with DWC and CSI2 platform register definitions. Runtime signals include DWC PHY FSM reaching idle/ULP, successful 1/2/4-lane stream start on supported ports, and no test-interface timeout logs.
