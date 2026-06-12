# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep/octep_rx.h

## Purpose
This header defines PF receive-side hardware and software data structures. It describes output queue descriptors, hardware response headers, RX offload flags, receive buffer tracking, per-queue/interface stats, and the `struct octep_oq` queue state used by RX processing.

## Important APIs/Data Structures
Important structures include `struct octep_oq_desc_hw`, `struct octep_oq_resp_hw_ext`, `struct octep_oq_resp_hw`, `struct octep_rx_buffer`, `struct octep_oq_stats`, `struct octep_iface_rx_stats`, and `struct octep_oq`. Offload macros include `OCTEP_RX_OFFLOAD_*`, `OCTEP_RX_IP_CSUM()`, and `OCTEP_RX_CSUM_VERIFIED()`. Static assertions lock descriptor and response header sizes.

## Control Flow
The header supports `octep_rx.c` control flow. Hardware writes packet length at the start of the first RX page, optionally followed by extended metadata. The queue tracks `host_read_idx`, `host_refill_idx`, `pkts_pending`, `last_pkt_count`, and `refill_count` so NAPI can consume completed descriptors and return credits.

## Dependencies
It depends on Linux networking, DMA address, page, and bit macro types through includers. It is included by `octep_main.h`, so most PF code sees OQ types through the central header.

## Integration Points
`struct octep_oq` embeds the register pointers initialized by chip setup and the `napi_struct` pointer assigned by main. RX stats feed `octep_get_stats64()` and ethtool. Firmware capability bits determine whether `struct octep_oq_resp_hw_ext` is present in each packet.

## Risks
Descriptor and response layout must match hardware exactly. `buffer_size`, `max_single_buffer_size`, and optional extended metadata must remain aligned with firmware-provided packet format. Ring index fields are manually wrapped and rely on power-of-two sizing and correct `ring_size_mask`.

## Test/Build Signals
Static assertions catch descriptor/header size drift. Runtime validation comes from successful RX queue setup, correct packet lengths, valid checksum offload behavior, and accurate per-queue RX stats.
