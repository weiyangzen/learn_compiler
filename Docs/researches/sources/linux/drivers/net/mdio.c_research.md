# Research: sources/linux/drivers/net/mdio.c

## Purpose
Provides generic helper functions for MDIO-compatible transceivers, especially clause 45 PHY probing, link status, ethtool link settings, auto-negotiation restart, register flag updates, and MII ioctl handling.

## Important APIs/Data Structures
Exports `mdio45_probe`, `mdio_set_flag`, `mdio45_links_ok`, `mdio45_nway_restart`, `mdio45_ethtool_ksettings_get_npage`, and `mdio_mii_ioctl`. The central input is `struct mdio_if_info`, which supplies `mdio_read`, `mdio_write`, `prtad`, `mmds`, and mode support flags.

## Control Flow
Clause 45 probe scans MMDs 1 through 5, looks for present-device status, then reads DEVS registers to populate `mmds`. Link checks clear latched status/fault bits, then re-read current status. Ethtool settings infer port type, supported modes, advertising, partner modes, speed, duplex, and MDI-X state from standard MDIO registers. Ioctl handling validates C22/C45 addressing or emulates common C22 registers over C45 MMDs.

## Dependencies
Uses Linux MDIO register definitions, ethtool legacy link mode conversion helpers, MII ioctl structures, and capability constants from networking headers.

## Integration Points
Called by network drivers with custom MDIO accessors that want common PHY/PCS behavior without owning a `phy_device`. Exported symbols form a shared library surface for in-tree modules.

## Risks
The helpers rely on caller-provided read/write functions and valid `mmds`; bad callbacks can produce misleading link modes. C22 emulation only covers a small register set. Negative MDIO reads are not uniformly fatal in all decoding paths.

## Test/Build Signals
Build signal is successful export of the MDIO helper module. Runtime signals are correct clause 45 detection, ethtool output matching PHY capabilities, ioctl reads/writes for both C22 and C45 addresses, and stable behavior when AN MMDs are absent.
