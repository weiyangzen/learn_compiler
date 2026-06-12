# Research: sources/linux/drivers/net/ethernet/hisilicon/hns/hns_dsaf_ppe.h

## Purpose
`hns_dsaf_ppe.h` defines the PPE interface used by the HNS DSAF driver. It provides hardware sizing constants, RSS/TSO limits, queue-id and port-mode enums, PPE stats/control structures, and function prototypes exported by `hns_dsaf_ppe.c`.

## Important APIs/Data Structures
Important constants include `HNS_PPE_SERVICE_NW_ENGINE_NUM`, `HNS_PPE_DEBUG_NW_ENGINE_NUM`, `HNS_PPE_COM_NUM`, `PPE_COMMON_REG_OFFSET`, `PPE_REG_OFFSET`, `ETH_PPE_DUMP_NUM`, `ETH_PPE_STATIC_NUM`, `HNS_PPEV2_RSS_IND_TBL_SIZE`, `HNS_PPEV2_RSS_KEY_SIZE`, and `HNS_PPEV2_MAX_FRAME_LEN`. `enum ppe_qid_mode` encodes hardware queue mapping modes for different DSAF modes. `struct hns_ppe_hw_stats` stores accumulated PPE counters. `struct hns_ppe_cb` is the per-PPE channel control block, including IO base, stats, RSS shadow table, and RSS key. `struct ppe_common_cb` represents a PPE common block and owns a counted flexible array of `hns_ppe_cb`.

## Control Flow
The header itself has no runtime flow. It shapes runtime flow by making PPE initialization allocate `struct ppe_common_cb` with `ppe_num` entries, by exposing per-channel control calls for TSO/RSS, and by defining dump/stat counts that ethtool paths use when walking PPE data.

## Dependencies
It includes `linux/platform_device.h`, `hns_dsaf_main.h`, `hns_dsaf_mac.h`, and `hns_dsaf_rcb.h`. This makes PPE definitions depend on DSAF device ownership, MAC configuration, and RCB setup APIs. The structures assume objects with `io_base` fields can use the common DSAF MMIO helper macros.

## Integration Points
The header is included by PPE implementation and by other DSAF/HNS code that needs to initialize PPE, reset common blocks, drain TX FIFO state, collect stats/registers, or configure RSS/TSO. It is also the bridge between PPE and RCB because the PPE implementation invokes RCB common setup through declarations pulled in here.

## Risks
The counted flexible array annotation requires allocations to use `struct_size()` with `ppe_num`; any manual allocation could under-size the object. Dump and stat count constants must stay synchronized with implementation and ethtool aggregation. RSS key/table sizes are hardware ABI values, so changing them would break register programming. The header couples PPE to RCB, making include-order and subsystem lifetime mistakes easier.

## Test/Build Signals
Compile-time signals include successful builds of files including this header and no flexible-array or prototype mismatches. Runtime validation is indirect: PPE init succeeds, ethtool stats counts match strings, RSS set/get paths accept the declared table/key sizes, and register dumps allocate exactly `ETH_PPE_DUMP_NUM` entries.
