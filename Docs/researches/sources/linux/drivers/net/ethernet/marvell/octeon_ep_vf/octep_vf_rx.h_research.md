# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_rx.h

## Purpose
Declares receive-side descriptor formats, receive offload metadata, queue statistics, interface statistics, and the `octep_vf_oq` output queue state used by the Octeon EP VF driver.

## Important APIs/Data Structures
- `struct octep_vf_oq_desc_hw` is the 16-byte hardware RX descriptor with packet buffer DMA address and an unused info pointer.
- `struct octep_vf_oq_resp_hw` is the 8-byte big-endian packet-length header written at the start of each RX buffer.
- `struct octep_vf_oq_resp_hw_ext` is an optional 8-byte extended response carrying RX offload flags.
- `struct octep_vf_rx_buffer` tracks the host page and packet length for each descriptor.
- `struct octep_vf_oq_stats` and `struct octep_vf_iface_rx_stats` track per-ring and hardware-interface receive counters.
- `struct octep_vf_oq` holds queue identity, NAPI/netdev/device pointers, descriptor/buffer arrays, MMIO register pointers, indices, refill counters, buffer sizing, and DMA metadata.

## Control Flow
The header does not execute logic, but its structures drive `octep_vf_rx.c`: descriptors are allocated, pages are posted, hardware writes response headers, and the driver converts pages to SKBs while updating queue indices and statistics.

## Dependencies
Depends on kernel DMA, networking, NAPI, page, and bit macro types. It also references `struct octep_vf_device`, defined in the main driver headers.

## Integration Points
`octep_vf_oq` is the receive queue object stored in the device private structure and used by setup, refill, NAPI polling, and teardown paths. The offload flags integrate firmware-reported checksum support with netdev RX checksum features.

## Risks
- The static descriptor-size assertions protect the hardware ABI; any layout change would break DMA interpretation.
- RX length is big-endian in hardware response data and must always be converted before SKB sizing.
- Optional extended headers change the packet data offset and maximum single-buffer payload size.

## Test/Build Signals
Compile-time `static_assert()` checks validate ABI sizes. Runtime signals include successful NAPI RX, correct checksum state on received SKBs, absence of refill allocation failures, and sane per-OQ packet/byte counters.
