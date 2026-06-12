# Research: sources/linux/drivers/media/dvb-frontends/tda18271c2dd_maps.h

## Purpose
`tda18271c2dd_maps.h` supplies the table data used by the TDA18271C2 tuner implementation for standards, RF calibration, PLL settings, gain taper, RF bands, image rejection, and thermometer conversion.

## Important APIs and Data Structures
`enum HF_S` names analog and digital standards, including DVB-T 6/7/8 MHz and DVB-C 6/7/8 MHz. `m_StandardTable` maps standards to IF frequency, bandwidth, EP3 bits, and EB22 values. The map arrays provide breakpoints for band-pass filter, RF calibration capacitance, main/calibration PLL post-dividers, gain taper, temperature drift, image rejection, CID target values, RF bands, and thermometer decoding.

## Control Flow
The header has no executable functions. The implementation searches these ordered, sentinel-terminated tables with `SearchMap1`, `SearchMap2`, `SearchMap3`, and `SearchMap4` to select the first frequency breakpoint that covers the requested RF frequency.

## Dependencies
It assumes the structure types declared in `tda18271c2dd.c` are already visible before inclusion. It is not a standalone public header.

## Integration Points
`tda18271c2dd.c` includes this file to drive `CalcMainPLL()`, `CalcCalPLL()`, `CalibrateRF()`, `RFTrackingFiltersCorrection()`, and `ChannelConfiguration()`. The RF band table also seeds calibration points used during initial filter curve calculation.

## Risks
The tables must remain sorted by ascending frequency and properly terminated where sentinel termination is used. Frequency gaps or wrong breakpoint values produce tuning or calibration failures. Because this file depends on types from the C file, reusing it elsewhere requires preserving include order.

## Test and Build Signals
Build validation ensures the table types match the implementation declarations. Runtime signals include successful map lookups across the full 47.125 MHz to 865 MHz range, successful calibration in all seven RF bands, and correct IF selection for DVB-T and DVB-C standards.
