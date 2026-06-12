# Research: sources/linux/drivers/net/ethernet/synopsys/dwc-xlgmac-net.c

## Purpose
This file implements the XLGMAC Linux netdev behavior: open/close, transmit, NAPI polling, interrupts, timers, restart recovery, feature toggles, MTU changes, VLAN filter updates, receive SKB assembly, and statistics.

## Important APIs/Data Structures
It exposes `xlgmac_get_netdev_ops()`. Key callbacks are `xlgmac_open()`, `xlgmac_close()`, `xlgmac_xmit()`, `xlgmac_get_stats64()`, `xlgmac_change_mtu()`, `xlgmac_set_features()`, and NAPI poll functions `xlgmac_one_poll()`/`xlgmac_all_poll()`. It uses `struct xlgmac_pdata`, channels, rings, packet info, descriptor ops, hardware ops, NAPI structs, and TX timers.

## Control Flow
Open calculates RX buffer size, allocates channels/rings, initializes restart work and timers, then starts hardware/NAPI/IRQs/queues. Xmit prepares descriptor counts for checksum/TSO/VLAN/frags, stops the subqueue if descriptors are insufficient, maps the SKB, records bytes to the TX queue, and delegates descriptor programming to hardware ops. Interrupts schedule per-channel or shared NAPI and mask/disable relevant interrupts. TX poll completes descriptors, frees mappings, updates BQL, and wakes queues. RX poll decodes descriptors through `dev_read()`, assembles SKBs from header/payload pages, handles multi-descriptor packets and context descriptors, applies checksum/VLAN/RSS metadata, and submits via GRO. Close stops queues, timers, DMA, IRQs, NAPI, and frees rings.

## Dependencies
It depends on netdev, NAPI, IRQ, timer, SKB/GRO, TCP/TSO, VLAN, DMA synchronization, descriptor ops, and hardware ops.

## Integration Points
Installed by `dwc-xlgmac-common.c`. Descriptor implementation supplies allocation and mapping; hardware implementation supplies register programming and descriptor decode.

## Risks
`xlgmac_all_poll()` divides the budget by `rx_ring_count`, so zero or malformed hardware ring counts would be fatal. Restart paths assume workqueue, RTNL, IRQ, NAPI, and ring state are consistently ordered. Partial RX packet state is saved in descriptor metadata and can leak complexity across polls.

## Test/Build Signals
Exercise interface open/close, multiqueue TX, TX timeout recovery, shared and per-channel IRQ modes, TSO/checksum/VLAN/RSS/GRO, MTU changes, RX memory pressure, and high-rate traffic with coalescing.
