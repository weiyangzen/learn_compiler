# Research: sources/linux/drivers/net/wireless/ath/ath12k/dp.h

## Purpose

`dp.h` is the central common datapath contract for ath12k. It defines ring wrappers, monitor state, descriptor cookies, link descriptor banks, per-pdev and per-device datapath state, architecture operation hooks, datapath statistics, inline helpers, and the public datapath lifecycle APIs implemented by `dp.c` and consumed by TX/RX/HTT/debug paths.

## Important APIs/Data Structures

- Ring wrappers: `struct dp_srng`, `struct dp_rxdma_ring`, `struct dp_rxdma_mon_ring`, and `struct dp_tx_ring` hold HAL ring IDs, DMA allocation details, locks, and TX completion status state.
- Monitor state: `struct ath12k_mon_data`, `struct dp_mon_mpdu`, and `struct ath12k_pdev_mon_stats` track monitor PPDU/MPDU parsing and status-buffer state.
- Descriptor state: `struct ath12k_rx_desc_info`, `struct ath12k_tx_desc_info`, `struct ath12k_spt_info`, and cookie masks/macros define RX/TX host descriptor pools and firmware cookie conversion.
- Link descriptors: `struct dp_link_desc_bank` and constants such as `DP_LINK_DESC_BANKS_MAX`, `DP_LINK_DESC_ALLOC_SIZE_THRESH`, and cookie macros define memory banking for hardware link descriptors.
- `struct ath12k_pdev_dp` stores per-radio datapath state, including monitor rings, TX pending counters, PPDU stats lists, and peer TX stats.
- `struct ath12k_dp` stores common device datapath state: rings, descriptor pages, pdev RCU pointers, peer list/rhashtable, locks, architecture ops, statistics, REO queues, and hardware-group identity.
- `struct ath12k_dp_arch_ops` is the abstraction for hardware-generation-specific datapath operations.
- Inline wrappers such as `ath12k_dp_arch_reo_cmd_send()`, `ath12k_dp_arch_rx_assign_reoq()`, `ath12k_dp_service_srng()`, and `ath12k_dp_to_pdev_dp()` centralize access to ops and RCU pdev pointers.
- Public prototypes cover vdev TX attach, pdev allocation/free, peer setup/cleanup, SRNG setup/cleanup, link descriptor setup/cleanup, and descriptor cookie lookup.

## Control Flow

The header does not run control flow itself, but its structure dictates the runtime path. Device setup fills `struct ath12k_dp`, creates rings and descriptor pools, and publishes pdev pointers. Interrupt service code calls `ath12k_dp_service_srng()` through architecture ops. RX/TX completion paths convert firmware cookies with `ath12k_dp_get_rx_desc()` and `ath12k_dp_get_tx_desc()`. Peer, vdev, and pdev lifecycles use the prototypes declared here to attach datapath resources to higher-level ath12k/mac80211 objects.

## Dependencies

- Forward declares core ath12k objects and uses HAL, mac80211, DMA, RCU, list, spinlock, timer, completion, and rhashtable types through included project/kernel headers.
- Depends on hardware parameter constants such as `ATH12K_MAX_DEVICES`, `MAX_RADIOS`, `ATH12K_HW_MAX_QUEUES`, and HAL ring constants.
- Depends on architecture-specific ops being installed before common wrappers are used.

## Integration Points

- Implemented substantially by `dp.c`, with RX/TX-specific pieces in other datapath files.
- Used by `dp_htt.c` for pdev lookup, peer lookup context, PPDU stats storage, and `ath12k_ab_to_dp()`.
- Used by `dp_cmn.h` as part of shared common datapath declarations and MLO-aware peer/vif state.
- Exposes symbols needed by debugfs station stats and HTT monitor/stat configuration paths.

## Risks

- This header is a high-fanout ABI inside the driver; changes to `struct ath12k_dp` or `ath12k_pdev_dp` can affect interrupt handling, TX/RX completion, debugfs, and peer lifecycles.
- Many ring sizes are fixed macros. Hardware-parameter changes must be checked against HAL maximums and memory use.
- RCU use for `dp_pdevs` is documented in the struct comment; readers that skip RCU can race teardown.
- Architecture ops wrappers assume `dp->ops` and each callback are valid.
- Cookie bit allocations must stay synchronized with descriptor pool sizing and firmware expectations.

## Test/Build Signals

- Build signals include all architecture ops initializers matching `struct ath12k_dp_arch_ops` and all users respecting prototype changes.
- Runtime signals include successful SRNG setup, interrupt service through `ath12k_dp_service_srng()`, valid descriptor cookie resolution, and stable pdev teardown under RCU.
- Static review should check macro arithmetic for ring sizes, descriptor page counts, and cookie masks whenever hardware limits change.
