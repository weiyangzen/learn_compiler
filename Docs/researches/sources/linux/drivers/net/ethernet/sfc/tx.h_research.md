# Research: sources/linux/drivers/net/ethernet/sfc/tx.h

## Purpose
This header provides internal transmit-path declarations shared by SFC TX source files. It also classifies SKBs by the checksum offload queue type they require.

## Important APIs/Data Structures
It declares `efx_tx_limit_len()` and defines `efx_tx_csum_type_skb()`. The inline helper returns no checksum queue type, outer checksum, inner checksum, or both outer and inner checksum based on `skb->ip_summed`, encapsulation state, checksum start offset, GSO segment count, partial GSO, and UDP tunnel checksum flags.

## Control Flow
The inline helper first rejects SKBs without `CHECKSUM_PARTIAL`. For encapsulated packets whose checksum starts at the inner transport header, it selects inner checksum and may add outer checksum for multi-segment UDP tunnel checksum offload. Otherwise it selects outer checksum offload.

## Dependencies
It includes `<linux/types.h>` and relies on SKB checksum/GSO helpers and SFC queue-type constants defined by the wider driver headers included by callers.

## Integration Points
`efx_hard_start_xmit()` uses `efx_tx_csum_type_skb()` to select an appropriate queue with `efx_get_tx_queue()`. NIC-specific code can use `efx_tx_limit_len()` to split DMA descriptors according to hardware limits.

## Risks
The helper assumes advertised netdevice features already restrict checksum offload to supported IPv4/IPv6 cases. If feature flags become broader than queue support, queue selection can fail later in the transmit path.

## Test/Build Signals
Build tests should cover callers with complete SKB and queue-type definitions. Runtime tests should include non-checksum SKBs, ordinary IPv4/IPv6 checksum offload, encapsulated inner checksum offload, and UDP tunnel GSO cases requiring both inner and outer checksums.
