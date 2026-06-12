# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3_ethtool.h

## Purpose

`hns3_ethtool.h` defines the small support structures used by `hns3_ethtool.c`. It does not implement behavior; it provides typed records for stat descriptors, SFP module probing, private flag callbacks, link extended state mappings, and ring parameter snapshots.

## Important APIs/data structures

- `struct hns3_stats` stores an ethtool statistic name and byte offset. `hns3_ethtool.c` uses arrays of these descriptors to generate per-queue stat names and read counter values from `struct hns3_enet_ring`.
- `struct hns3_sfp_type` holds the first bytes needed from module EEPROM to classify SFP/QSFP/QSFP28 module formats and EEPROM sizes.
- `struct hns3_pflag_desc` maps a private flag name to a handler that applies the flag to a `net_device`.
- `struct hns3_ethtool_link_ext_state_mapping` maps a firmware/hardware link diagnosis status code to ethtool link extended state and substate values.
- `struct hns3_ring_param` snapshots TX descriptor count, RX descriptor count, and RX buffer length for ringparam change/rollback logic.

## Control flow

This header has no control flow. Its structures are populated in static tables or stack variables in `hns3_ethtool.c`. The most important flow relationship is that `hns3_ring_param` stores old and new ring settings before `hns3_set_ringparam()` stops the device and attempts ring reinitialization.

## Dependencies

- `<linux/ethtool.h>` supplies `ETH_GSTRING_LEN`, ethtool link extended state enums, and related ethtool types.
- `<linux/netdevice.h>` supplies `struct net_device` for private flag handler prototypes.
- The concrete statistics offsets referenced by `struct hns3_stats` depend on definitions from `hns3_enet.h`, though this header intentionally keeps only the generic descriptor shape.

## Integration points

- Included by `hns3_ethtool.c`; no other listed source file uses it directly.
- Private flag descriptors call back into handlers in `hns3_ethtool.c`, which then update HNAE3 handle private flags and request promisc-mode updates through `hns3_enet.c`.
- Link extended state mappings are consumed by `hns3_get_link_ext_state()` to translate AE diagnosis status into ethtool-visible state.
- Ring snapshots integrate with `hns3_enet.c` ring initialization/finalization APIs during ethtool ringparam changes.

## Risks

- `hns3_stats.stats_offset` is an integer offset into C structures; if source structures grow or reorder, table users must remain consistent.
- `hns3_pflag_desc.handler` is mandatory for changed flags in current usage. A NULL handler would crash when a flag is toggled.
- Link extended substate uses a raw `u8`; enum additions with wider values would require revisiting the field type.
- `hns3_ring_param` is only a parameter snapshot, not a full ring backup. It must not be mistaken for preserving descriptor memory or DMA state.

## Test/build signals

- Compile coverage through `hns3_ethtool.c` validates all structure definitions and includes.
- Ettool stats, private flags, ringparam changes, and link extended state calls are the runtime paths that indirectly validate this header's structures.
