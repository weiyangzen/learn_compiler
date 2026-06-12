# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3_enet.h

## Purpose

`hns3_enet.h` is the shared NIC-layer interface for the HNS3 Ethernet driver. It defines the hardware descriptor bit layout, ring/register constants, packet type enums, per-ring/per-vector/private state structures, inline register and ring helpers, and the exported function prototypes used by the main netdev implementation, ethtool support, tracepoints, debug code, and reset/loopback helpers.

## Important APIs/data structures

- `enum hns3_nic_state` defines driver state bits such as TESTING, RESETTING, INITED, DOWN, DISABLED, REMOVING, service flags, hardware TX checksum support, advanced RX descriptor layout, and TX push enablement.
- Ring register constants cover RX/TX descriptor base, descriptor count, head/tail, free/empty BD counters, error registers, ring enable registers, vector coalescing offsets, and CQ-period-mode registers.
- Descriptor bitfield macros describe TX descriptor fields for L3/L4 types, checksums, VLANs, TSO, tunnel metadata, FE/VLD flags, timestamps, MSS, and hardware checksum; RX macros describe VLAN/tag parsing, L2/L3/L4 errors, GRO metadata, ptype, timestamp validity, and descriptor validity.
- `struct hns3_desc` is the packed hardware descriptor shared by TX and RX. It overlays DMA address, checksum/timestamp fields, TX metadata words, and RX metadata words.
- `struct hns3_desc_cb` tracks the software-side buffer associated with one descriptor: DMA address, CPU buffer, private object, page offset/send bytes, length, reuse/refill flags, descriptor type, and page reference bias.
- `struct ring_stats` contains the per-ring counters exposed through netdev stats and ethtool per-queue stats.
- `struct hns3_enet_ring`, `struct hns3_enet_ring_group`, `struct hns3_enet_tqp_vector`, and `struct hns3_nic_priv` are the central runtime state containers for rings, ring groups, IRQ/NAPI vectors, coalescing/DIM state, and per-netdev private data.
- Inline helpers include `ring_space()`, MMIO read/write helpers, `hns3_nic_resetting()`, ring-to-netdev/device/DMA-direction helpers, page sizing, ring-group iteration, handle/AE ops lookup, and GL/RL time conversions.
- Exported prototypes include ethtool setup, channel changes, ring cleanup/init/reset/finalization, TX xmit, RX cleanup, vector coalescing register writes, promisc update requests, reset notification, debugfs, `hns3_shinfo_pack()`, max-channel lookup, CQ-period init, and external loopback prepare/restore.

## Control flow

The header has no executable top-level control flow, but it defines the state and helper contracts used by the driver. Runtime flow typically starts from `hns3_nic_priv`, which owns an array of `hns3_enet_ring` objects: the first half are TX rings and the second half are RX rings. Rings are linked into TX/RX `hns3_enet_ring_group` lists under a `hns3_enet_tqp_vector`, which also owns the NAPI object and IRQ information.

TX/RX code uses `struct hns3_desc` plus `struct hns3_desc_cb` as a paired hardware/software descriptor model. Hardware-visible fields live in the packed descriptor, while buffer lifetime, DMA mapping, SKB/page ownership, and reuse state live in the control block.

Coalescing state flows from `hns3_nic_priv` defaults into each vector's TX/RX ring groups. DIM work adjusts `struct hns3_enet_coalesce` and writes GL/QL/RL registers through the exported vector coalescing functions.

Reset/open/close checks are driven by bits in `priv->state`; the inline `hns3_nic_resetting()` centralizes the common reset-state guard used by netdev and ethtool paths.

## Dependencies

- Linux headers for DIM, VLAN handling, page_pool types, barriers, ethtool channel types, netdev types, DMA types, IRQ affinity, NAPI, SKB shared info, and hardware register access.
- `hnae3.h` supplies queue, handle, AE ops, device capabilities, TC, reset, loopback, ring type, debug, and format constants referenced throughout this header.
- IP/TCP/UDP/GRE header forward declarations are used by header unions that are later populated in `hns3_enet.c`.
- The header assumes Linux kernel bit helpers such as `BIT`, `BIT_ULL`, `GENMASK`, `READ_ONCE`, `round_down`, and endian annotations.

## Integration points

- `hns3_enet.c` is the primary implementation consumer for almost every type and macro in this header.
- `hns3_ethtool.c` consumes `hns3_nic_priv`, ring structures, ring stats offsets, state bits, coalescing helpers, ring constants, and exported functions.
- `hns3_trace.h` depends on `struct hns3_desc`, `struct hns3_enet_ring`, and `hns3_shinfo_pack()`.
- Debug and DCB modules integrate through the declared `hns3_dbg_*()` and `hns3_dcbnl_setup()` entry points.
- The HNAE3 core uses exported reset and client helpers indirectly through function pointers established in `hns3_enet.c`.

## Risks

- `struct hns3_desc` is a packed hardware ABI. Field order, sizes, endianness, or bit definitions must not change without matching hardware/firmware expectations.
- `struct hns3_enet_ring` has a union for TX-only and RX-only members. Code must only access the side that matches `HNAE3_IS_TX_RING()`.
- `ring_space()` relies on memory-ordering pairs with TX cleanup and xmit. Changing it without preserving acquire/release semantics can break queue stop/wake logic.
- Descriptor count constants and min/max pending constraints must remain aligned with hardware expectations, especially the multiple-of-eight programming model.
- Page order and buffer-size helpers are shared by RX allocation, page_pool configuration, and descriptor programming; inconsistent changes can cause invalid DMA lengths or refill failures.
- State bits are shared across netdev, reset, ethtool, and selftest paths. Adding bits or reusing positions can silently change control-flow guards.

## Test/build signals

- This header is validated mainly through successful builds of `hns3_enet.c`, `hns3_ethtool.c`, tracepoint generation, and any debug/DCB consumers.
- Compiler warnings around packed descriptor access, endian conversions, missing prototypes, or bit shifts are strong signals of contract drift.
- Runtime validation should exercise descriptor setup through TX/RX traffic, ethtool stats/ring/coalesce paths, reset handling, and tracepoint enablement because all consume the declared layouts.
