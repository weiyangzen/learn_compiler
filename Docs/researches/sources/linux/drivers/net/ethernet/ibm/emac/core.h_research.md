# Research: sources/linux/drivers/net/ethernet/ibm/emac/core.h

## Purpose

`core.h` defines the private state, feature model, sizing helpers, statistics layout, and ethtool register-dump format shared by the IBM 4xx EMAC core and helper blocks.

## Important APIs/Data Structures

- `NUM_TX_BUFF` and `NUM_RX_BUFF` mirror `CONFIG_IBM_EMAC_TXB/RXB` and are compile-time bounded to 256 descriptors each.
- `emac_rx_size()`, `emac_rx_skb_size()`, and `emac_rx_sync_size()` derive MAL RX descriptor size, SKB allocation size, and DMA sync span from MTU.
- `struct emac_stats` and `struct emac_error_stats` define the ethtool statistic ABI that must stay aligned with `emac_stats_keys` in `core.c`.
- `struct emac_instance` is the complete per-EMAC private object, covering netdev, registers, dependencies, PHY/MDIO state, bridge handles, MAL descriptors, SKB rings, stats, work, and locks.
- `EMAC_FTR_*` bits describe hardware variants and workarounds; `emac_has_feature()` gates code by compiled-in possible features and device-specific flags.
- `emac_ethtool_regs_hdr` and `emac_ethtool_regs_subhdr` describe composite register dumps that include MAL, EMAC, and optional ZMII/RGMII/TAH blocks.

## Control Flow

This header has no standalone runtime flow, but its helpers directly shape `core.c` flow. Probe fills `struct emac_instance`, `emac_has_feature()` gates optional attach/configure paths, ring allocation uses the RX size helpers, multicast hashing uses the XAHT macros, and ethtool register-dump callbacks use the component flags and version constants.

## Dependencies

The header includes core kernel, netdev, DMA, spinlock, DCR, and I/O headers, then pulls in local EMAC register, PHY, ZMII, RGMII, MAL, TAH, and debug definitions. That makes it the central include for the EMAC subdriver family.

## Integration Points

`core.c` owns most fields, while `mal.c` consumes `struct mal_commac` callbacks embedded in `struct emac_instance`. ZMII/RGMII/TAH helpers are referenced through platform-device handles and feature bits. The ethtool register ABI in this header coordinates all subcomponent dump routines.

## Risks

Changing `struct emac_stats`, `struct emac_error_stats`, or `EMAC_ETHTOOL_STATS_COUNT` without updating string keys breaks ethtool output. Descriptor count changes affect MAL ring memory layout. Feature bits are conditionally compiled, so adding a device-tree property without Kconfig alignment can silently disable paths. XAHT shift values must match hardware register layout.

## Test/Build Signals

Compilation checks descriptor limits and missing declarations across the EMAC family. Runtime validation comes indirectly through successful probe, ethtool statistics count matching names, multicast filtering behavior, MTU sizing, and register dumps that parse with the expected component headers.
