# Research: sources/linux/drivers/net/ethernet/sfc/siena/tx.h

## Purpose
`tx.h` contains Siena TX-path internal declarations, currently centered on checksum-offload queue classification for SKBs.

## Important APIs/data structures
- `efx_tx_csum_type_skb()` returns a TX queue type bitmask needed to satisfy the SKB checksum offload requirements.
- It may return `0`, `EFX_TXQ_TYPE_OUTER_CSUM`, `EFX_TXQ_TYPE_INNER_CSUM`, or both inner and outer checksum flags for encapsulated tunnel GSO.

## Control flow
The helper first rejects non-`CHECKSUM_PARTIAL` SKBs. For encapsulated packets whose checksum starts at the inner transport header, it selects inner checksum offload, plus outer checksum offload for non-partial UDP tunnel GSO needing outer header checksum. Otherwise it selects outer checksum offload.

## Dependencies
The helper depends on SKB checksum/GSO metadata, `skb_checksum_start_offset()`, `skb_inner_transport_offset()`, `SKB_GSO_PARTIAL`, `SKB_GSO_UDP_TUNNEL_CSUM`, and driver queue type constants from `net_driver.h`.

## Integration points
`efx_siena_hard_start_xmit()` uses this helper before selecting the hardware TX queue. Netdev feature advertisement must remain consistent with these assumptions; the code assumes advertised checksum offloads cover IPv4 and IPv6 cases already validated by the stack.

## Risks
Misclassification sends packets to a queue without the required checksum support or over-selects queue types that may not exist. Encapsulation behavior relies on SKB metadata being correctly set by the stack and tunnel code.

## Test/build signals
Build signal is availability of queue type constants and SKB helpers. Runtime signals include checksum offload correctness for normal, encapsulated, GSO, and UDP tunnel packets.
