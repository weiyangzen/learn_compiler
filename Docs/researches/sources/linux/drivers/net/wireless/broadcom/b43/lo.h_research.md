# Research: sources/linux/drivers/net/wireless/broadcom/b43/lo.h

## Purpose
This header defines the G-PHY local oscillator calibration state and public LO control APIs for B43.

## Important APIs and Data Structures
`struct b43_loctl` stores signed I/Q LO control values. `struct b43_lo_calib` binds one calibrated control pair to baseband and RF attenuation values plus a calibration timestamp and list node. `struct b43_txpower_lo_control` owns RF/BB attenuation lists, the cached DC lookup table, the calibration list, power-vector and TX-control timestamps, TX bias/magnification values, and the saved power vector.

Public functions are `b43_lo_g_adjust`, `b43_lo_g_adjust_to`, `b43_gphy_dc_lt_init`, `b43_lo_g_maintenance_work`, `b43_lo_g_cleanup`, and `b43_lo_g_init`. Expiration constants define recalibration cadence for LO settings, power vectors, and TX-control measurements.

## Control Flow
Implementation code uses this state to cache calibrated LO values, refresh them when expired, update hardware DC lookup tables, and adjust the current LO control pair during G-PHY operation. Initialization and maintenance calls manage hardware power-control data separately from normal cached calibration.

## Dependencies
The header includes `phy_g.h` for `struct b43_bbatt`, `struct b43_rfatt`, and attenuation-list definitions. It also depends on list heads, jiffies/HZ, and the B43 wireless device forward declaration.

## Integration Points
G-PHY code owns and populates `struct b43_txpower_lo_control`. `lo.c` implements the declared APIs, and `debugfs.c` reads the structures for the `loctls` report.

## Risks
The calibration list must be initialized and cleaned up correctly to avoid leaks. Expiration values are tied to a 15-second periodic maintenance cadence. `B43_LOCTL_POISON` is a debugging sentinel and must never become a hardware control value.

## Test and Build Signals
Build coverage follows `CONFIG_B43_PHY_G`. Runtime signals include initialized attenuation lists, non-empty or refreshed calibration entries after adjustment, DC lookup-table updates for hardware power control, and clean list cleanup at device teardown.
