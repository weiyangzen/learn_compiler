# Research: sources/linux/include/linux/linkmode.h

## Purpose
`linkmode.h` provides bitmap helpers for Ethernet link-mode advertisement and capability masks sized by ethtool's link-mode bit count.

## Important APIs/Data Structures
Inline helpers wrap generic bitmap operations for `__ETHTOOL_LINK_MODE_MASK_NBITS`: zero, fill, copy, and, or, empty, andnot, equal, intersects, subset, and setting an array of bit indices. Bit operations are aliased as `linkmode_test_bit`, `linkmode_set_bit`, `linkmode_clear_bit`, and `linkmode_mod_bit`. Non-inline functions resolve and set pause advertisement with `linkmode_resolve_pause()` and `linkmode_set_pause()`.

## Control Flow
Most calls directly invoke bitmap helpers with the fixed ethtool link-mode mask width. Pause resolution compares local and partner advertised modes and writes negotiated TX/RX pause booleans.

## Dependencies
It includes `linux/bitmap.h`, `linux/ethtool.h`, and `uapi/linux/ethtool.h`.

## Integration Points
Network drivers and PHY/MAC code use these helpers to manage supported, advertising, and link-partner mode masks for ethtool reporting and autonegotiation decisions.

## Risks
All bitmaps passed to these helpers must be allocated with enough bits for `__ETHTOOL_LINK_MODE_MASK_NBITS`. Array setters trust indices. UAPI bit-count changes require all storage definitions to remain consistent.

## Test/Build Signals
Build with networking and ethtool users. Runtime signals include ethtool link-mode reporting, autonegotiation advertisement changes, pause negotiation, and driver capability mask operations across new link modes.
