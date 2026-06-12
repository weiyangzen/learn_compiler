# Research: sources/linux/drivers/net/wireless/broadcom/b43legacy/phy.h

## Purpose
This header defines the b43legacy PHY register map, PHY table selectors, antenna and interference mode enums, and the public PHY service API used by the rest of the driver.

## Important APIs/Data Structures
Important constants include `B43legacy_PHY_BASE`, `B43legacy_PHY_OFDM`, `B43legacy_PHY_EXTG`, OFDM table selectors such as `B43legacy_OFDMTAB_*`, PHY version masks, antenna mode values, and interference mode values. The declared API covers PHY locking, MMIO access, initialization, calibration, RX antenna selection, antenna diversity, PHY connection, LO measurement and adjustment, transmit power recalculation, baseband attenuation, and power-save control bits.

## Control Flow
The header itself has no runtime flow, but it shapes call order: callers lock PHY access when needed, initialize TSSI tables and PHY state during device setup, then use calibration, LO, antenna, and power functions during channel/radio changes and periodic maintenance. `has_loopback_gain()` is an inline capability test used by calibration code.

## Dependencies
It depends on Linux integer types and forward-declares `struct b43legacy_wldev`. Register constants are consumed by `phy.c`, `radio.c`, `xmit.c`, and related b43legacy code that uses low-level PHY routes and table selectors.

## Integration Points
This is the shared contract between b43legacy core/radio/sysfs/transmit paths and the PHY implementation. The interference mode values are surfaced through sysfs, and antenna constants map mac80211 or driver policy into hardware programming.

## Risks
Register constants are direct hardware ABI. Incorrect masks, route bits, or table numbers can silently program the wrong PHY block. There are two declarations of `b43legacy_put_attenuation_into_ranges`, so any future signature change must update both. The enum values must remain consistent with sysfs and radio interference mode handling.

## Test/Build Signals
Compile the b43legacy driver to catch signature drift. Runtime validation belongs to `phy.c`: PHY initialization, OFDM table writes, antenna selection, interference mode changes, and TX power updates should all work on supported revisions.
