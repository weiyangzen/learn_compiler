# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cxgb4_ethtool.c

## Purpose
`cxgb4_ethtool.c` implements the cxgb4 netdev ethtool interface. It reports driver/link/statistics state, configures link, FEC, pause, rings, coalescing, RSS indirection, EEPROM, flash images, ntuple filters, dumps, module EEPROM, private flags, and offline loopback self-tests.

## Important APIs/Data Structures
- `cxgb_ethtool_ops` is the operation table installed by `cxgb4_set_ethtool_ops()`.
- String tables define stats, adapter stats, loopback stats, private flags, self-test names, and flash-region names.
- `struct queue_port_stats` and `struct adapter_stats` aggregate SGE queue, KTLS, and adapter doorbell/write-coalescing counters.
- Link helpers translate between firmware port capabilities and ethtool link modes: `from_fw_port_mod_type()`, `speed_to_fw_caps()`, `fw_caps_to_lmm()`, and `lmm_to_fw_caps()`.
- FEC helpers translate firmware/common-code FEC state to and from ethtool FEC masks.
- EEPROM helpers use `EEPROM_MAGIC`, `eeprom_rd_phys()`, `eeprom_wr_phys()`, `get_eeprom()`, and `set_eeprom()`.
- Flash helpers validate firmware, PHY, boot, and bootcfg signatures and dispatch to `t4_fw_upgrade()`, `t4_load_phy_fw()`, `t4_load_boot()`, or `t4_load_bootcfg()`.
- Filter helpers manage per-port `cxgb4_ethtool_filter` state and translate ethtool flow specs to cxgb4 filter rules.

## Control Flow
The netdev setup path calls `cxgb4_set_ethtool_ops()`, after which ethtool invokes callbacks directly. Read-only callbacks gather live adapter state from firmware/register helpers and cached `port_info` fields. Configuration callbacks validate requested values, update cached link or queue state, and commit changes through firmware mailbox/config APIs when the adapter is initialized.

Flashing first verifies that cxgb4 is the firmware master, loads the requested firmware file, detects image regions for all-region updates, validates signatures/sizes, and flashes each region. Ntuple filter insertion parses an ethtool flow rule, asks `cxgb4_flow_rule_replace()` to install it, then records the returned TID at the requested location; deletion looks up the stored TID and calls `cxgb4_flow_rule_destroy()`. Dump callbacks size and collect cudbg dumps through `cxgb4_cudbg_collect()`.

## Dependencies
The file depends on Linux ethtool, firmware loading, MDIO/I2C module EEPROM definitions, and the cxgb4 internals exposed by `cxgb4.h`, `t4_regs.h`, `t4fw_api.h`, `cxgb4_cudbg.h`, `cxgb4_filter.h`, and `cxgb4_tc_flower.h`. It uses adapter fields for link config, SGE queues, RSS arrays, TID/filter tables, PTP clock, firmware versions, and dump state.

## Integration Points
User space reaches this file through `ethtool` netlink/ioctl operations on cxgb4 netdevs. Link and FEC changes integrate with `t4_link_l1cfg()`, RSS writes with `cxgb4_write_rss()`, flash with firmware image loaders, module EEPROM with firmware I2C reads, ntuple filters with the cxgb4 filter/TC flower pipeline, and diagnostic dump collection with cudbg. Initialization and cleanup of ethtool filter metadata is exposed through `cxgb4_init_ethtool_filters()` and `cxgb4_cleanup_ethtool_filters()`.

## Risks
Many setters are only valid before or after full initialization; ring sizes cannot change after `CXGB4_FULL_INIT_DONE`, RSS indirection requires at least one previous interface bring-up, and filters require full initialization. Flashing has high operational risk and depends on master-PF ownership and correct image detection. EEPROM writes require a magic value and careful PF range enforcement. Link-mode translation must remain aligned with firmware capabilities as new speeds and media types are added. Filter location accounting depends on synchronized bitmap and TID arrays per port.

## Test/Build Signals
Build signals include successful linkage of every `cxgb_ethtool_ops` callback and optional TLS stats fields. Runtime validation includes `ethtool -i`, stats, register dump, ring/coalesce get/set, link/FEC/pause get/set, RSS indirection read/write after initialization, EEPROM read/write with magic, flash rejection for invalid images, module EEPROM reads on supported optics, ntuple add/list/delete, cudbg dump collection, private flag toggling, and offline loopback self-test behavior.
