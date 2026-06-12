# Research: sources/linux/include/uapi/linux/mdio.h

## Purpose
This header exports register numbers and bit definitions for MDIO Clause 45 Ethernet PHY manageable devices, including PMA/PMD, PCS, PHYXS, auto-negotiation, EEE, BASE-T1, and vendor areas.

## Important APIs/data structures
- `MDIO_MMD_*` constants identify manageable device addresses.
- Register constants name generic, media-dependent, LASI, EEE, 10G/25G/50G/100G, BASE-T1, and auto-negotiation registers.
- Bit masks define control/status fields such as reset, low power, loopback, speed selection, device presence, PMA/PCS type, link faults, transmit disable, receive signal detect, extended ability, EEE ability/advertisement, and Clause 73/T1 advertisement fields.
- Macros such as `MDIO_DEVS_PRESENT(devad)` derive presence bitsets.

## Control flow
PHY drivers and tools read or write MDIO registers by MMD and register number, then interpret bits with these macros. Configuration flows typically reset/configure control registers, advertise capabilities, monitor status/fault registers, and update link mode based on PMA/PCS/AN state.

## Dependencies
The header depends on `linux/types.h` and `linux/mii.h`; many bit definitions alias Clause 22 MII constants such as `BMCR_*` and `BMSR_*`.

## Integration points
It integrates with Ethernet PHY drivers, ethtool link-mode reporting, MDIO bus accessors, phylib/phylink, and userspace diagnostics that understand raw PHY registers.

## Risks
Some generic speed definitions are explicitly deprecated because PCS and PMA encodings diverge beyond older speeds. Register numbers overlap by MMD, so consumers must always pair a register with its correct device. Bit definitions are hardware protocol ABI and must not be renumbered. New link modes require careful extension without reusing masks.

## Test/build signals
Signals include PHY driver compile coverage, ethtool link-mode tests, MDIO read/write emulation tests, link negotiation tests for EEE and BASE-T1, and regression tests for deprecated speed macro behavior.
