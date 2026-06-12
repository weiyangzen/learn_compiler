# Research: sources/linux/drivers/net/ethernet/hisilicon/hns/hns_dsaf_rcb.c

## Purpose
`hns_dsaf_rcb.c` implements the DSAF RCB ring/common hardware layer. It allocates RCB common control blocks, maps ring IO and IRQ resources, initializes RX/TX ring registers, controls interrupts, configures coalescing, resets rings, waits for descriptors to drain, and exposes per-ring/common stats and register dumps.

## Important APIs/Data Structures
Public APIs include `hns_rcb_common_get_cfg()`, `hns_rcb_common_free_cfg()`, `hns_rcb_common_init_hw()`, `hns_rcb_common_init_commit_hw()`, `hns_rcb_get_cfg()`, `hns_rcb_get_queue_mode()`, `hns_rcb_init_hw()`, interrupt helpers for v1/v2, ring enable/reset/wait helpers, coalescing getters/setters, `hns_rcb_update_stats()`, `hns_rcb_get_stats()`, string/count helpers, and register dump helpers. The implementation centers on `struct rcb_common_cb`, `struct ring_pair_cb`, `struct hnae_queue`, and the RX/TX `struct hnae_ring` members inside each queue.

## Control Flow
Configuration begins with `hns_rcb_common_get_cfg()`, which determines ring count from `dsaf_mode`, computes VF/queue mode, records common IO/physical bases, and stores the object in `dsaf_dev->rcb_common[]`. `hns_rcb_get_cfg()` iterates all rings, assigns IO bases, port IDs, IRQ numbers from the platform device, and initializes RX/TX ring software fields. Hardware setup in `hns_rcb_common_init_hw()` clears/masks common exceptions, checks the init-ready flag, sets descriptor counts, default coalescing, endian mode, and v1/v2 FNA/FA/TSO mode bits. Per-ring `hns_rcb_init_hw()` writes descriptor DMA base, BD size, BD count, and packet-line registers for RX and TX.

## Dependencies
The file includes DSAF main, PPE, and RCB headers, and relies on register constants/helpers from `hns_dsaf_reg.h`. It uses platform IRQ lookup, `hnae_queue`/`hnae_ring` ring primitives from `hnae.h`, `AE_IS_VER1()` and `HNS_DSAF_IS_DEBUG()` hardware selectors, and PPE common counters for per-QID stats. Linux DMA descriptors are assumed already allocated by the higher HNAE ring setup before `hns_rcb_init_hw()` programs base addresses.

## Integration Points
PPE initialization calls RCB common allocation/configuration and commits RCB hardware after PPE reset. The netdev path uses RCB-provided `hnae_queue` rings for TX/RX, IRQs, NAPI, buffer allocation, and coalescing. Ethtool uses the RCB string/count/stats/register routines through AE aggregation. Queue mode and ring count decisions align with DSAF switch/service/debug modes and with platform IRQ numbering.

## Risks
Ring count and IRQ-index formulas differ between v1/v2 and debug/service modes; mismatches produce wrong interrupts or missing queues. `hns_rcb_set_tx_coalesced_frames()` only accepts `1`, while RX has range checks against descriptor count and hardware limits. Register dump functions use fixed indices and sentinel values, so count constants must remain synchronized. Reset loops are bounded and log failures but do not hard-fail callers. Stats combine local RCB counters with PPE common QID counters, so queue index consistency is critical.

## Test/Build Signals
Build signals include successful compilation with HNAE/DSAF headers and platform IRQ APIs. Runtime checks include probe finding valid IRQs, `RCB_COM_CFG_INIT_FLAG_REG` reporting ready, no ring reset timeout logs, successful packet TX/RX over all queues, ethtool coalesce get/set behavior within documented ranges, and ethtool register/stat dumps matching `HNS_RCB_COMMON_DUMP_REG_NUM`, `HNS_RCB_RING_DUMP_REG_NUM`, and `HNS_RING_STATIC_REG_NUM`.
