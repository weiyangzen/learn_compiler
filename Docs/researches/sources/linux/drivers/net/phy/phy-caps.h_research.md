# Research: sources/linux/drivers/net/phy/phy-caps.h

## Purpose
`phy-caps.h` is an internal phylib header for converting among speed/duplex capabilities, ethtool link modes, PHY interface modes, and link-medium constraints.

## Important APIs/data structures
The anonymous enum defines dense `LINK_CAPA_*` capability bits from 10 half-duplex through 1.6T full-duplex, with `LINK_CAPA_ALL` covering the full range. `struct link_capabilities` pairs a speed, duplex, and ethtool link-mode mask. Declared APIs include `phy_caps_init()`, `phy_caps_speeds()`, `phy_caps_linkmode_max_speed()`, `phy_caps_valid()`, `phy_caps_linkmodes()`, `phy_caps_from_interface()`, lookup helpers by linkmode or speed/duplex, `phy_caps_medium_get_supported()`, and `phy_caps_mediums_from_linkmodes()`.

## Control flow
There is no implementation flow in this header. It declares the capability vocabulary and lookup/conversion functions implemented elsewhere in phylib. Callers are expected to initialize capability tables, then use the helpers to validate or derive link modes based on speeds, duplex settings, interfaces, media, and lane counts.

## Dependencies
The header depends on Linux ethtool and phylib types, including `__ETHTOOL_DECLARE_LINK_MODE_MASK`, `phy_interface_t`, and `enum ethtool_link_medium`.

## Integration points
This header is included by internal phylib code that needs consistent capability conversion. It sits below individual PHY drivers: drivers typically expose supported link modes, while phylib uses these helpers to reason about valid combinations and media limitations.

## Risks
The enum ordering and `LINK_CAPA_ALL` assume `__LINK_CAPA_MAX` remains within the width accepted by `GENMASK()`. Adding new speeds requires synchronized implementation-table updates, or lookups will become incomplete. Duplex is stored as `unsigned int`, so callers must pass standard duplex constants consistently.

## Test/build signals
Build signals include successful compilation of phylib users including this internal header. Functional signals should cover speed enumeration, max-speed filtering, speed/duplex validation, linkmode conversion, interface-derived capabilities, reverse lookup behavior, medium/lane filtering, and handling of the highest defined speeds.
