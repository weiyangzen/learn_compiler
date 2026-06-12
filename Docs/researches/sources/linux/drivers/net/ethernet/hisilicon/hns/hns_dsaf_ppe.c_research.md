# Research: sources/linux/drivers/net/ethernet/hisilicon/hns/hns_dsaf_ppe.c

## Purpose
`hns_dsaf_ppe.c` implements the HNS DSAF PPE control path. It allocates per-common and per-port PPE control blocks, resets and initializes PPE hardware, programs queue-id mode, TSO/RSS/VLAN/checksum settings, waits for transmit FIFOs to drain, and exposes PPE stats and register dumps to higher layers.

## Important APIs/Data Structures
Key public entry points are `hns_ppe_init()`, `hns_ppe_uninit()`, `hns_ppe_reset_common()`, `hns_ppe_wait_tx_fifo_clean()`, `hns_ppe_update_stats()`, `hns_ppe_get_strings()`, `hns_ppe_get_stats()`, `hns_ppe_get_regs()`, `hns_ppe_set_tso_enable()`, `hns_ppe_set_rss_key()`, and `hns_ppe_set_indir_table()`. The file operates on `struct ppe_common_cb`, `struct hns_ppe_cb`, `struct dsaf_device`, and `struct hns_ppe_hw_stats` from the PPE header. `hns_ppe_common_get_cfg()` uses a flexible-array allocation sized by service/debug mode, while `hns_ppe_get_cfg()` fills each per-PPE `io_base`, index, parent pointer, and device pointer.

## Control Flow
Initialization starts in `hns_ppe_init()`: for each PPE common block it allocates PPE and RCB common config, fills per-PPE and per-RCB ring config, then calls `hns_ppe_reset_common()`. `hns_ppe_reset_common()` resets the PPE common block, initializes every PPE channel with an existing MAC, initializes RCB common hardware, and commits RCB common state. Per-channel initialization resets the channel, masks exceptions, chooses GE or XGE port mode based on debug/service mode, enables checksum checks, clears counters, and on v2 hardware programs VLAN-strip disable, maximum frame length, default RSS key, and RSS indirection. Uninitialization resets active PPE channels and clears the owning pointers.

## Dependencies
The file depends on `hns_dsaf_ppe.h`, which pulls in DSAF core, MAC, RCB, and register helpers. It uses `dsaf_read_dev()`, `dsaf_write_dev()`, and bitfield helpers from `hns_dsaf_reg.h`, reset hooks from `dsaf_dev->misc_op`, Linux allocation and timing APIs, and `netdev_rss_key_fill()` for default RSS material. It directly calls RCB routines from `hns_dsaf_rcb.c` during combined PPE/RCB setup.

## Integration Points
PPE objects are stored in `dsaf_dev->ppe_common[]` and are consumed by MAC/AE paths for RSS, TSO, stats, and register dump operations. RCB stats read PPE common per-QID counters, so PPE counter layout must remain aligned with RCB queue indices. Ethtool stats and register callbacks reach this file through AE operations and aggregate its string/count/data interfaces with MAC and RCB data.

## Risks
Queue-id mode is selected from `dsaf_dev->dsaf_mode`; unsupported modes fail initialization. RSS programming is v2-only, so callers must honor hardware version checks. `hns_ppe_uninit()` calls `hns_rcb_common_free_cfg()` as well as freeing PPE config, making PPE and RCB lifetimes tightly coupled. Register dump indices are hard-coded, so adding or removing dumped registers without updating `ETH_PPE_DUMP_NUM` and consumers risks buffer mismatches. FIFO drain waits are bounded by `HNS_MAX_WAIT_CNT`; persistent packets cause `-EBUSY` and may indicate a broader reset requirement.

## Test/Build Signals
Build coverage comes from the HNS Ethernet driver configuration that compiles this source with the DSAF stack. Runtime signals include successful probe, absence of PPE queue mode errors, clean `hns_ppe_wait_tx_fifo_clean()` returns during stop/reset, stable ethtool PPE stats, correct RSS distribution on v2 hardware, and ethtool register dump length matching `ETH_PPE_DUMP_NUM`.
