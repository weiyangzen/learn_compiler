# Research: sources/linux/drivers/net/ethernet/sfc/siena/net_driver.h

## Purpose
`net_driver.h` is the central private data-model header for the sfc_siena driver. It defines queue, channel, NIC, RSS, filter, MTD, link, statistics, interrupt, XDP, and NIC-type abstractions shared by the implementation files.

## Important APIs/Data Structures
- Constants define channel/queue limits, MTU bounds, TX queue type bits, RX buffer sizing, XDP head/tail room, and frame padding.
- `struct efx_buffer` and `struct efx_special_buffer` describe coherent DMA memory and buffer-table backed rings.
- `struct efx_tx_buffer` and `struct efx_tx_queue` model TX descriptor software state, DMA mappings, completion counters, timestamp fields, TSO/PIO/XDP flags, and cacheline-separated producer/consumer fields.
- `struct efx_rx_buffer`, `struct efx_rx_page_state`, and `struct efx_rx_queue` model RX descriptors, page-backed buffers, page recycling, refill thresholds, XDP RX queue info, and per-queue stats.
- `struct efx_channel` groups event, RX, and TX queues plus NAPI, IRQ, RFS, PTP sync-event, and RX pipeline state.
- `struct efx_nic` is the top-level NIC state and owns PCI/device identity, queues/channels, MCDI, port/link/PHY data, filters, flush state, PTP, XDP, stats, locks, work items, and hardware mapping.
- `struct efx_nic_type` is the hardware-operation vtable for probe, reset, queues, events, filters, MTD, PTP, SR-IOV, stats, MAC/port, and feature metadata.
- Inline helpers provide channel/queue lookup, ring access, TX/RX fill-level calculations, timestamp flags, and feature aggregation.

## Control Flow
The header does not run by itself, but it defines the dispatch pattern used throughout the driver: common code calls `efx->type` hooks for hardware-specific behavior, while shared helpers manipulate generic queue/channel/NIC state. Queue processing uses monotonic producer/consumer counters masked into power-of-two rings. Channel iteration macros walk `efx->channel[]` in forward or reverse order.

## Dependencies
- Includes Linux networking, PCI, MDIO, MTD, workqueue, locking, busy-poll, and XDP headers.
- Includes local `enum.h`, `bitfield.h`, and `filter.h`.
- Forward-declares PTP and self-test structures used across subsystems.

## Integration Points
- Every listed source file includes this header directly or indirectly.
- `efx_nic_type` ties hardware-specific files to generic lifecycle, datapath, ethtool, filter, MTD, and PTP code.
- `struct efx_nic` is stored in netdev private memory and is the shared object passed through almost every API.
- RX/TX/event helpers are consumed by `rx.c`, `rx_common.c`, `nic.c`, `nic_common.h`, and hardware-specific queue code.

## Risks
- This header is high blast-radius: field layout and helper semantics affect fast paths, interrupt paths, reset paths, and optional features.
- Several helpers rely on invariants not enforced locally, such as valid channel indices, initialized queue rings, and power-of-two masks.
- Cacheline layout comments indicate performance-sensitive sharing; moving fields can create contention.
- Many fields have lock requirements documented in comments; violating those requirements can race port state, filters, RFS, stats, or PTP.

## Test/Build Signals
- Build coverage is broad because most driver files depend on these definitions.
- Runtime signals include queue bring-up, interrupt handling, RX/TX datapath stability, ethtool stats/register dumps, filter operations, MTD registration, XDP operation, and PTP timestamping.
- Static sanity comes from inline paranoid warnings and use of typed structs/function pointers across NIC type tables.
