# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_ethtool.h

## Purpose

`ice_ethtool.h` provides shared data structures and lookup tables used by the ICE ethtool implementation. Its main role is converting ICE firmware/Admin Queue PHY type bits into Linux ethtool link-mode bits and supporting the extended register dump format used for SerDes equalization data.

The header is data-heavy rather than behavior-heavy. It centralizes link-mode mapping so `ice_ethtool.c` can iterate over PHY type masks and fill `struct ethtool_link_ksettings`.

## Important APIs and Data Structures

- `struct ice_phy_type_to_ethtool` stores one ICE Admin Queue link speed mask and one ethtool link-mode bit.
- `struct ice_serdes_equalization_to_ethtool` stores TX and RX SerDes equalization parameters returned by firmware.
- `struct ice_regdump_to_ethtool` packages equalization data for up to four SerDes lanes in the private tail of an ethtool register dump.
- `struct ice_port_topology` records the physical mapping from a logical port to PCS port, primary SerDes lane, lane count, and PCS quad.
- `ICE_PHY_TYPE()` builds entries for PHY-type lookup tables using `ICE_AQ_LINK_SPEED_*` and `ETHTOOL_LINK_MODE_*_BIT` constants.
- `phy_type_low_lkup[]` maps low 64-bit ICE PHY type bits to ethtool link modes from 100M through 100G.
- `phy_type_high_lkup[]` maps high ICE PHY type bits to 100G and 200G PAM4/extended modes.

## Control Flow

This header does not define executable control flow beyond static table initialization. The consuming flow in `ice_ethtool.c` is:

1. Read supported or advertised PHY type low/high bitmasks from firmware, NVM, media capability, or link default override state.
2. Iterate `phy_type_low_lkup[]` and `phy_type_high_lkup[]`.
3. For each set PHY type bit, add the corresponding ethtool link mode to `supported`.
4. If the requested speed mask or advertised PHY mask matches, add the same bit to `advertising`.

For register dumps, `ice_get_port_topology()` fills `struct ice_port_topology`, then `ice_get_extended_regs()` reads SerDes equalization values into `struct ice_regdump_to_ethtool`.

## Dependencies

The header assumes ICE Admin Queue link speed constants, ICE PHY type bit numbering, and Linux ethtool link-mode constants are visible before or through the including translation unit. The comment explicitly ties table indexes to `ICE_PHY_TYPE_LOW_*` and `ICE_PHY_TYPE_HIGH_*` definitions.

It is included by `ice_ethtool.c`, which supplies the functional context and the Admin Queue calls needed to populate these structures.

## Integration Points

- `phy_type_low_lkup[]` and `phy_type_high_lkup[]` integrate firmware PHY capability reporting with Linux ethtool link-mode reporting.
- `struct ice_regdump_to_ethtool` defines the private extension appended after the fixed register address dump in `ice_get_regs()`.
- `struct ice_port_topology` is shared by extended register dump and FEC statistic collection to locate the relevant PCS/SerDes resources for a logical port.

## Risks

- The lookup arrays depend on exact bit-index alignment with ICE firmware PHY type definitions. A mismatch silently reports the wrong supported or advertised link mode.
- New hardware PHY types must be added to the correct low/high table, or ethtool will underreport capabilities.
- Duplicate link speeds can map to different media-specific ethtool modes. Collapsing them incorrectly would lose media detail.
- `struct ice_regdump_to_ethtool` has space for four SerDes lanes; callers must reject larger lane counts before writing.
- The static lookup arrays live in a header. This is acceptable for local static constants but can increase object size if included by more translation units.

## Test and Build Signals

- Compile-time signal is successful resolution of all `ICE_AQ_LINK_SPEED_*`, `ETHTOOL_LINK_MODE_*_BIT`, and PHY type constants.
- Link-mode runtime checks should compare `ethtool <dev>` supported and advertised modes against known module/media/NVM capabilities across SFP, QSFP, copper, backplane, 100G, and 200G variants.
- Register dump validation should confirm `ethtool -d` returns the fixed register list plus a stable private equalization tail and does not overrun when lane count is one, two, or four.
