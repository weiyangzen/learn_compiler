# Research: sources/linux/drivers/net/ethernet/sfc/tx_tso.c

## Purpose
This file implements legacy SFC TCP segmentation offload, called TSO v1. It converts one GSO SKB into a sequence of hardware TSO option descriptors, repeated headers, and payload descriptors while preserving DMA unmap ownership.

## Important APIs/Data Structures
The central state is `struct tso_state`, which tracks output length, TCP sequence, IPv4 ID, per-segment space, current input fragment mapping, protocol, header offsets, base length, and header DMA mapping. The public entry point is `efx_enqueue_skb_tso()`. Internal helpers include `efx_tso_check_protocol()`, `tso_start()`, `tso_get_fragment()`, `tso_start_new_packet()`, `tso_fill_packet_with_fragment()`, and `efx_tx_queue_insert()`.

## Control Flow
`efx_enqueue_skb_tso()` validates that the queue supports TSO v1, checks protocol assumptions, maps the SKB linear header, obtains payload from either the linear area or the first fragment, emits the first TSO packet header, then loops filling packet payload and starting new packet descriptors at GSO boundaries. On success it marks data as mapped. On failure it unmaps the current fragment and header mapping, logs the error, and returns a code so the caller can unwind or fall back.

## Dependencies
It depends on Linux TCP/IP/VLAN/SKB/DMA APIs and SFC headers `net_driver.h`, `efx.h`, `io.h`, `nic.h`, `tx.h`, `workarounds.h`, and `ef10_regs.h`. It relies on the NIC `tx_limit_len` hook to split DMA descriptors.

## Integration Points
`tx.c` calls this when `skb_is_gso()` and `tx_queue->tso_version == 1`. The descriptor format integrates with EF10/DZ TX option fields such as `ESE_DZ_TX_OPTION_DESC_TSO`. Completion ownership integrates with `tx_common.c` by setting `EFX_TX_BUF_SKB`, `EFX_TX_BUF_CONT`, and DMA unmap fields.

## Risks
The code assumes TCP over IPv4 or IPv6, optional VLAN, checksum offload support, and headers fully present in the linear SKB area. Error paths must not double-unmap the header mapping; `header_unmap_len` is cleared when ownership transfers to the final header descriptor. IPv4 ID and TCP flags must be updated per segment exactly as firmware expects.

## Test/Build Signals
Build signals include descriptor bitfield constants and DMA/SKB APIs. Runtime tests should include IPv4 and IPv6 GSO, VLAN-tagged GSO, payload starting in linear data versus fragments, mapping failure unwind, and fallback to software TSO on `-EINVAL`.
