# Research: sources/linux/drivers/net/ethernet/freescale/dpaa2/dpmac.h

## Purpose
`dpmac.h` is the public local header for DPAA2 Data Path MAC control. It declares the DPMAC MC wrapper API plus semantic enums, attribute structures, link-state structures, option bits, advertised-speed bits, and counter IDs used by DPAA2 MAC users.

## Important APIs and Data Structures
- Session management functions: `dpmac_open()` and `dpmac_close()`.
- `enum dpmac_link_type` describes none, fixed, PHY, and backplane links.
- `enum dpmac_eth_if` enumerates MII/RMII/SMII/GMII/RGMII/SGMII/QSGMII/XAUI/XFI/CAUI/1000BASEX/USXGMII MAC interfaces.
- `struct dpmac_attr` returns object ID, max rate, interface type, and link type.
- Link option bits describe autonegotiation, half duplex, pause, and asymmetric pause; advertised bits describe supported advertised speeds and autonegotiation.
- `struct dpmac_link_state` carries rate, options, up state, state-valid flag, supported bitmap, and advertising bitmap.
- `enum dpmac_counter_id` enumerates ingress/egress frame-size buckets, byte counts, multicast/broadcast/unicast/error counters, VLAN/control/FCS counters, discard counters, and PFC class counters.
- Additional APIs expose single-counter reads, API version query, protocol setting, and batched statistics DMA.

## Control Flow
- The header contains declarations only; runtime flow is implemented in `dpmac.c`.
- Typical caller flow is open DPMAC by object ID, get attributes/API version, configure link state or protocol as MAC/PHY state changes, read counters/statistics, then close the token.

## Dependencies
- Forward-declares `struct fsl_mc_io` rather than including MC headers, keeping this header lightweight for local users.
- Requires kernel bit macros such as `BIT_ULL` to be available through including context.
- Coupled to `dpmac-cmd.h` and `dpmac.c` for command encoding but exposes only semantic types to callers.

## Integration Points
- Consumed by DPAA2 MAC support code and switch/Ethernet endpoint connection logic.
- The switch driver indirectly uses DPMAC state through `dpaa2_mac_*`, which is backed by these DPMAC APIs.
- Counter IDs and link-state fields provide the semantic bridge between Linux phylink/ethtool concepts and firmware DPMAC commands.

## Risks
- Enum values are ABI-facing because they are encoded into MC commands; changing order or numeric value can break firmware compatibility.
- The link speed advertised bitmap is sparse: `DPMAC_ADVERTISED_AUTONEG` uses bit 3 while 10G uses bit 4, so callers must not assume a dense speed-only bitmap.
- The header exposes many counters but does not describe which are supported by a given MAC/firmware version; callers must tolerate command errors or zero/unsupported results.
- Several comments contain spelling errors, but names and enum values should remain stable for compatibility.

## Test/Build Signals
- Compile tests should include this header from MAC users without requiring full command-layout definitions.
- Runtime signals include successful DPMAC open/close, attribute query, link-state propagation, protocol selection, and counter/statistics retrieval on hardware.
- API compatibility tests should compare enum numeric values against firmware documentation or known-good command traces.
