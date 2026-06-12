# Research: sources/linux/drivers/net/ethernet/freescale/dpaa2/dpaa2-eth.h

## Purpose

`dpaa2-eth.h` is the primary shared contract for the DPAA2 Ethernet driver. It defines buffer sizing, hardware annotation layouts, frame status bits, queue/channel limits, driver-private state, XDP and classification support structures, capability/version helpers, timestamp constants, and cross-file function declarations used by Ethernet core, ethtool, MAC integration, devlink, DCB, and XDP/AF_XDP code.

## Important APIs and Data Structures

- `struct dpaa2_eth_priv` is the driver-private state attached to the netdevice and includes queues, channels, buffer pools, MC handles, DPNI attributes, per-CPU stats, timestamp settings, MAC state, devlink state, XDP state, and offload/classification state.
- `struct dpaa2_eth_channel` models a DPIO/DPCON/NAPI channel, including buffer accounting, recycled buffers, XDP RXQ info, AF_XDP state, and a backing buffer pool.
- `struct dpaa2_eth_fq` models RX, TX confirmation, and RX error queues. It stores FQIDs, flow IDs, target CPU/channel, consume callback, stats, and batched XDP descriptors.
- `struct dpaa2_eth_swa` is the software annotation stored in the TX private area; the `enum dpaa2_eth_swa_type` distinguishes normal skb, SG skb, XDP frame, AF_XDP buffer, and software TSO cases.
- `struct dpaa2_fas`, `struct dpaa2_fapr`, and `struct dpaa2_faead` describe the hardware annotation areas for frame status, parser results, timestamps, and egress action descriptors.
- Inline accessors `dpaa2_get_hwa()`, `dpaa2_get_fas()`, `dpaa2_get_ts()`, `dpaa2_get_fapr()`, and `dpaa2_get_faead()` centralize annotation offsets.
- Inline helpers provide DPNI version comparison, feature checks, pause option decoding, TX headroom calculation, RX headroom calculation, and MAC presence/type checks under `mac_lock`.
- Public declarations expose ethtool ops, PTP globals, RX/TX/XDP helpers, DPBP allocation, classification key helpers, devlink helpers, DCB ops, and SG table cache helpers.

## Control Flow

This header does not execute control flow directly beyond inline helpers. Its definitions shape the runtime flow of `dpaa2-eth.c`: RX buffers are sized/aligned using constants here, FD annotation accessors locate status/timestamps/parser metadata, TX uses `dpaa2_eth_swa` to recover ownership at confirmation time, DPIO processing dispatches `dpaa2_eth_consume_cb_t` callbacks stored in `dpaa2_eth_fq`, and feature/version helpers choose firmware APIs.

The classification helpers declared here are implemented in `dpaa2-eth.c` and consumed by `dpaa2-ethtool.c` to translate user flow rules into DPNI keys and masks. MAC inline helpers assume callers hold `priv->mac_lock`, enforcing the locking model for runtime endpoint changes.

## Dependencies

The header includes Linux networking, VLAN, timestamping, devlink, XDP, FSL MC, DPIO, and DPAA2 FD APIs. It includes local DPNI command headers, trace/debugfs declarations, and `dpaa2-mac.h`. Optional DCB integration is exposed through `dpaa2_eth_dcbnl_ops`.

## Integration Points

- Included by the main Ethernet driver and ethtool support for shared private structures and helper declarations.
- Includes `dpaa2-mac.h`, making MAC state part of `struct dpaa2_eth_priv`.
- Exposes `dpaa2_ptp` and `dpaa2_phc_index` used by PTP and timestamp reporting code.
- Declares devlink helper functions that are implemented elsewhere but called from the core driver.
- Declares AF_XDP hooks `dpaa2_xsk_wakeup()`, `dpaa2_xsk_setup_pool()`, and `dpaa2_xsk_tx()` used by the core file.

## Risks

- `struct dpaa2_eth_swa` must remain smaller than `DPAA2_ETH_SWA_SIZE`; increasing fields can silently break TX annotation assumptions.
- Hardware annotation offsets and sizes must match WRIOP/DPNI firmware contracts; wrong offsets corrupt timestamp, parser, or status interpretation.
- Buffer sizes, headroom, and alignment constants are tightly coupled to RX/TX DMA layout and XDP constraints.
- Queue-count macros are used to size static arrays in `struct dpaa2_eth_priv`; firmware attributes must be validated before indexing.
- The duplicate declarations of `dpaa2_eth_allocate_dpbp()` and `dpaa2_eth_free_dpbp()` are harmless but signal the header has accumulated shared API surface.

## Test and Build Signals

- Compile-time signals include structure size/layout compatibility, available kernel features for XDP/devlink/DCB, and successful inclusion by all DPAA2 Ethernet files.
- Runtime signals appear through consumers: correct RX/TX annotation handling, no invalid SWA type warnings, successful RX classification rule programming, correct ethtool stats counts, and safe MAC endpoint changes under `mac_lock`.
- Useful validation includes building with and without optional DCB/debugfs, testing XDP and hardware timestamping paths that depend heavily on the constants and helpers in this header.
