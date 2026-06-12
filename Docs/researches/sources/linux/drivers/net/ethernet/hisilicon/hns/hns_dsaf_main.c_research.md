# Research: sources/linux/drivers/net/ethernet/hisilicon/hns/hns_dsaf_main.c

## Purpose

This file is the DSAF platform driver and hardware core for HNS. It parses device configuration, maps hardware resources, initializes DSAF fabric registers, manages TCAM/line MAC tables, exposes DSAF stats and register dumps, handles promiscuous TCAM entries, waits for packet drain, and wires DSAF together with MAC, PPE, and HNAE registration during probe.

## Important APIs/Data Structures

- Platform lifecycle is handled by `hns_dsaf_probe()` and `hns_dsaf_remove()` through `g_dsaf_driver`.
- `hns_dsaf_get_cfg()` parses OF/ACPI version, DSAF mode, queue descriptor count, reset offset, buffer size, resource mappings, DMA mask, and misc operation hooks.
- Hardware init helpers include `hns_dsaf_init_hw()`, `hns_dsaf_comm_init()`, `hns_dsaf_inode_init()`, `hns_dsaf_sbm_init()`, `hns_dsaf_tbl_init()`, and `hns_dsaf_voq_init()`.
- MAC table APIs exported to the MAC layer include `hns_dsaf_set_mac_uc_entry()`, `hns_dsaf_rm_mac_addr()`, `hns_dsaf_add_mac_mc_port()`, `hns_dsaf_del_mac_entry()`, `hns_dsaf_del_mac_mc_port()`, and `hns_dsaf_clr_mac_mc_port()`.
- `struct dsaf_drv_priv` carries the software TCAM mirror `soft_mac_tbl`.
- DSAF diagnostics use `hns_dsaf_update_stats()`, `hns_dsaf_get_stats()`, `hns_dsaf_get_strings()`, `hns_dsaf_get_sset_count()`, `hns_dsaf_get_regs()`, and `hns_dsaf_get_regs_count()`.

## Control Flow

- Probe allocates `struct dsaf_device` plus private data, parses configuration, initializes DSAF hardware, initializes MACs, initializes PPE, then registers the HNAE AE. Failure paths unwind in reverse order.
- Configuration determines DSAF hardware version from OF compatible or ACPI ids, converts the `mode` string into `enum dsaf_mode`, chooses DSAF enable and traffic-class mode, maps `ppe-base` and optionally `dsaf-base`, validates descriptor and buffer sizes, obtains misc ops, and sets a 64-bit DMA mask when possible.
- Hardware initialization resets the fabric, configures common DSAF mode, STP, queue ids, port types, PFC/pause, interrupt masks, inode port/priority mapping, SBM watermarks and SRAM init, TCAM/line defaults, and VOQ thresholds.
- TCAM programming is serialized with `tcam_lock`. Helpers write address/data/config registers, pulse hardware-valid bits, and maintain a software mirror for lookup and allocation.
- Unicast entries reject zero, broadcast, and multicast addresses; multicast entries support v2 fuzzy masks and set/clear destination port bits.
- Promiscuous mode reserves high TCAM entries for vague unicast and multicast matches and removes them on disable.

## Dependencies

- Listed local headers provide DSAF structures, MAC integration, misc operations, HNAE types, and register constants.
- MAC, PPE, RCB, and AE adapter APIs are called during probe and teardown.
- Linux platform, OF, ACPI, syscon, ioremap, DMA mask, vmalloc, and module-driver infrastructure.
- DSAF register access is through `dsaf_read_dev()`, `dsaf_write_dev()`, and bit/field helpers supplied by the included register/header layer.

## Integration Points

- `hns_dsaf_probe()` is the root integration point that orders DSAF, MAC, PPE, and HNAE initialization.
- `hns_dsaf_fix_mac_mode()` is called by MAC initialization to align DSAF port work-rate registers with PHY interface speed.
- The AE adapter calls DSAF stats, register dump, pause, promisc, and packet-clean APIs.
- MAC address and multicast operations in `hns_dsaf_mac.c` call into the TCAM APIs in this file.
- `hns_dsaf_set_promisc_mode()` provides a v1 global mix-mode path, while `hns_dsaf_set_promisc_tcam()` handles per-port TCAM entries.

## Risks

- The TCAM software mirror must stay synchronized with hardware; failures between hardware writes and mirror updates can break later lookup/removal.
- Promiscuous entries are allocated from the end of TCAM and rely on `tcam_max_num` reserving fuzzy entries on v2; off-by-one errors would collide with normal MAC entries.
- Initialization contains many hardware timing polls and magic thresholds; timeout failures return probe errors or runtime `-EBUSY`.
- `hns_dsaf_free()` resets hardware and frees `soft_mac_tbl` even debug mode skips DSAF initialization, so null handling of the table matters.
- Version-specific behavior is pervasive for SBM sizes, PFC pause, stats counts, promisc mode, and register offsets.

## Test/Build Signals

- Build signal: `module_platform_driver(g_dsaf_driver)` must compile with OF and ACPI match tables and all referenced MAC/PPE/AE functions.
- Probe signal: valid firmware must provide recognized `mode`, legal `desc-num`, supported `buf-size`, and required memory resources.
- Hardware signal: SBM init should observe all expected SRAM-init bits before `DSAF_CFG_READ_CNT` expires.
- Address signal: adding/removing UC/MC entries should update both hardware TCAM and `soft_mac_tbl`.
- Diagnostic signal: `hns_dsaf_get_regs_count()` returns 504, and stats count is 28 for v1 or 44 for v2.
