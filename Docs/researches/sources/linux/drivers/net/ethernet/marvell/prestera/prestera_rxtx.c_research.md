# Research: sources/linux/drivers/net/ethernet/marvell/prestera/prestera_rxtx.c

## Purpose
`prestera_rxtx.c` implements CPU-port packet RX/TX for Prestera switches using SDMA rings. It allocates DMA descriptors and SKBs, handles RX events through NAPI, inserts and removes Prestera DSA headers, and transmits packets from front-panel netdevs through the hardware SDMA queue.

## Important APIs and Data Structures
- Public APIs: `prestera_rxtx_switch_init()`, `prestera_rxtx_switch_fini()`, `prestera_rxtx_port_init()`, and `prestera_rxtx_xmit()`.
- `struct prestera_sdma_desc` is the packed 16-byte descriptor consumed by hardware.
- `struct prestera_sdma_buf` binds a descriptor, descriptor DMA address, SKB, buffer DMA address, and TX-use flag.
- `struct prestera_rx_ring` tracks one RX queue and its next descriptor index; there are `PRESTERA_SDMA_RX_QUEUE_NUM` queues with `PRESTERA_SDMA_RX_DESC_PER_Q` descriptors each.
- `struct prestera_tx_ring` tracks the single TX queue, next descriptor, max burst, and current burst count.
- `struct prestera_sdma` owns RX rings, TX ring, descriptor DMA pool, NAPI context, dummy NAPI netdev, TX recycle work, SDMA mapping base, and a TX spinlock.

## Control Flow
Switch initialization allocates `struct prestera_rxtx`, asks firmware/hardware to enable SDMA, creates a descriptor pool, initializes RX and TX rings, registers the RXTX hardware event handler, creates a dummy NAPI netdev, and enables NAPI.

RX ring initialization disables queues, allocates per-queue buffer arrays, allocates descriptors and SKBs, chains descriptors into circular lists, writes each queue's descriptor base to hardware, then enables RX queues. On a packet event, the handler masks RX interrupts and schedules NAPI. `prestera_sdma_rx_poll()` walks all RX queues until budget or all queues are empty, trims the received SKB to the descriptor packet length, replaces or copies the buffer, parses the Prestera DSA tag, maps it to a `prestera_port`, restores a normal Ethernet frame, applies hardware VLAN acceleration metadata, reports traps through devlink, batches packets on a list, and finally submits them with `netif_receive_skb_list()`.

TX setup allocates and chains the descriptor ring and writes the queue base. `prestera_rxtx_xmit()` ensures DSA headroom, pushes a DSA header with the egress hardware device/port, and calls `prestera_sdma_xmit()`. The SDMA TX path locks the TX ring, checks descriptor availability, pads and maps the SKB, writes descriptor buffer/length data, waits after each burst window if needed, marks descriptor ownership for DMA, starts the hardware queue, and schedules recycle work. Recycle work frees sent descriptors and consumes SKBs after ownership returns to CPU.

Teardown disables NAPI, unregisters the event handler, cancels TX recycle work, frees descriptor pool entries, unmaps DMA buffers, frees SKBs, destroys the pool, and frees the `rxtx` object.

## Dependencies
- Prestera DSA helpers from `prestera_dsa.h`.
- Prestera hardware register read/write and event APIs from `prestera_hw.h`.
- Prestera port lookup and switch state from `prestera.h`.
- Devlink trap reporting through `prestera_devlink.h`.
- Kernel DMA pool, DMA mapping, workqueue, NAPI, SKB, VLAN, and netdevice APIs.

## Integration Points
- Called by switch probe/remove to initialize and tear down CPU-port packet I/O.
- Called by per-port setup to reserve `PRESTERA_DSA_HLEN` headroom.
- Netdev transmit paths call `prestera_rxtx_xmit()` for packets leaving a Prestera port.
- Hardware RXTX events drive NAPI scheduling; received packets are returned to the Linux networking stack through the owning `prestera_port` netdev.
- Devlink traps use the DSA CPU code from received packets.

## Risks
- RX and TX init paths can return early after partial ring allocation without immediately freeing all previously allocated descriptors; callers rely on higher-level unwind only for some paths.
- `prestera_sdma_rx_skb_alloc()` maps `skb->data` with `skb->len`, but newly allocated SKBs initially have zero length; this is suspicious for receive buffers and depends on the local SKB allocation expectations.
- `prestera_rxtx_xmit()` returns `NET_XMIT_DROP` after a failed DSA build without freeing the modified SKB in this function.
- TX always reports `NETDEV_TX_OK`, dropping on internal ring or mapping failures and incrementing `tx_dropped`; queue backpressure is not exposed through `NETDEV_TX_BUSY`.
- Descriptor ownership and DMA ordering rely on barriers; regressions in ring update order can cause hard-to-debug hardware races.

## Test and Build Signals
- Build must resolve Prestera DSA, devlink trap, event, and register helpers.
- Runtime smoke tests should confirm switch init/fini, port init headroom, TX packet egress with DSA insertion, RX packet ingress with DSA stripping, VLAN tag propagation, and devlink trap reports.
- Stress tests should cover RX allocation failure fallback, TX ring saturation, event masking/unmasking, and repeated init/fini without leaked descriptors or SKBs.
