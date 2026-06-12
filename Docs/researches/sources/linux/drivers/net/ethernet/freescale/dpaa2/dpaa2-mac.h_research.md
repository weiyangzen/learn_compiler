# Research: sources/linux/drivers/net/ethernet/freescale/dpaa2/dpaa2-mac.h

## Purpose

`dpaa2-mac.h` declares the shared DPAA2 DPMAC support interface. It defines the MAC state object used by Ethernet and switch drivers and publishes helpers for opening/closing DPMAC MC objects, connecting/disconnecting phylink, starting/stopping link management, and retrieving MAC ethtool/statistical data.

## Important APIs and Data Structures

- `struct dpaa2_mac_stats` stores DMA memory and IOVA addresses for counter-index and counter-value arrays used by bundled DPMAC statistics reads.
- `struct dpaa2_mac` contains the FSL MC DPMAC device, DPMAC link state and attributes, owning netdevice, MC portal, DPMAC API version, feature bits, phylink config/object, PHY interface mode, DPMAC link type, optional PCS, firmware node, optional SerDes PHY, and stat bundles for ethtool/RMON/pause/control/MAC stats.
- `dpaa2_mac_is_type_phy()` classifies DPMAC link types that should be managed through phylink: `DPMAC_LINK_TYPE_PHY` and `DPMAC_LINK_TYPE_BACKPLANE`.
- Public function declarations cover lifecycle, phylink connection, ethtool string/count retrieval, legacy ethtool stats, standardized RMON/pause/control/MAC stats, and link start/stop.

## Control Flow

The header itself only has the inline `dpaa2_mac_is_type_phy()` helper. Runtime flow is implemented in `dpaa2-mac.c`: callers allocate/populate `struct dpaa2_mac`, call `dpaa2_mac_open()`, optionally call `dpaa2_mac_connect()` for PHY/backplane links, call start/stop around netdevice open/close, and then disconnect/close during teardown.

## Dependencies

The header depends on OF, MDIO, OF net helpers, phylink, local DPMAC command headers, and generic kernel types. It intentionally keeps only declarations and the shared object layout so both Ethernet and switch code can use the same MAC support library.

## Integration Points

- Included by `dpaa2-eth.h`, which embeds `struct dpaa2_mac *mac` in Ethernet private state.
- Used by `dpaa2-eth.c` for endpoint connection and link lifecycle.
- Used by switch ethtool support for MAC stats and phylink-backed switch port link settings.
- The stats functions are called from both Ethernet and switch ethtool implementations to append DPMAC counters after DPNI/DPSW counters.

## Risks

- The structure is shared across multiple drivers, so changing fields or lifecycle expectations can break Ethernet and switch consumers.
- `dpaa2_mac_is_type_phy()` returns false for NULL, allowing callers to treat absent MACs as non-PHY links, but callers that dereference `mac` still need their own presence checks.
- Stats DMA fields are managed by `dpaa2-mac.c`; callers must not free or mutate them directly.

## Test and Build Signals

- Compile validation should include both Ethernet and switch users to catch declaration or structure layout changes.
- Runtime signals are indirect: MAC endpoint connect/disconnect works, phylink-backed ethtool operations succeed, and DPMAC stats are appended correctly to Ethernet and switch ethtool output.
