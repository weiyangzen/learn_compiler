# Research: sources/linux/drivers/net/xen-netback/rx.c

## Purpose
This file implements the backend-to-frontend receive path: packets arriving on the backend netdev are queued internally, copied into frontend-provided RX grant slots, and completed on the Xen RX ring. It also tracks guest RX stalls and drops old queued packets to avoid holding foreign pages indefinitely.

## Important APIs/Data Structures
The externally used APIs are `xenvif_rx_queue_tail`, `xenvif_have_rx_work`, and `xenvif_kthread_guest_rx`. Internal state is captured by `struct xenvif_pkt_state`, which tracks the skb, remaining length, current frag iterator, extra-info records, and current ring slot while serializing one packet into Xen RX responses.

Important queue fields include `rx_queue`, `rx_queue_len`, `rx_queue_max`, `rx_slots_needed`, `last_rx_time`, `stalled`, Xen RX ring indices, and `rx_copy` batch arrays. Per-skb expiry is stored in `XENVIF_RX_CB(skb)->expires`.

## Control Flow
`xenvif_rx_queue_tail` appends host skbs to the per-queue internal RX queue, updates the number of needed frontend slots for the head skb, and stops the corresponding netdev TX queue if byte pressure exceeds `rx_queue_max`. The guest RX kthread waits in `xenvif_wait_for_rx_work` until enough frontend slots are available, a stall/ready transition is due, the thread should stop, or the VIF is disabled.

When work is ready, `xenvif_rx_action` repeatedly calls `xenvif_rx_skb` up to `RX_BATCH_SIZE`. `xenvif_rx_skb` dequeues one skb, builds optional GSO, XDP-headroom, and hash extra-info records, consumes frontend RX requests, emits the first data response and any extra slots, and schedules grant-copy operations via `xenvif_rx_copy_add`. `xenvif_rx_copy_flush` batches `gnttab_batch_copy`, overwrites failed response statuses, pushes responses, notifies the frontend, and frees completed skbs.

Stall logic drops carrier when the guest has not supplied needed slots for `stall_timeout`, restores carrier when slots return, and purges expired queued skbs based on the drain timeout.

## Dependencies
The file depends on `common.h`, Xen RX ring macros and event channels, grant-table copy APIs, Linux skb fragment traversal, GSO/hash/checksum metadata, wait queues, kthreads, jiffies timeouts, and netdev TX queue flow control.

## Integration Points
`interface.c` queues outbound skbs from `ndo_start_xmit` and starts this kthread from `xenvif_connect_data`. `netback.c` supplies the wake helper and module parameters. `xenbus.c` negotiates frontend features such as GSO, hash, and XDP headroom that determine which extra slots are emitted. The frontend counterpart is `xen-netfront.c`, which provides RX requests and interprets data and extra-info responses.

## Risks
The receive path must keep `rx_slots_needed` synchronized with the queue head or it can sleep while work is possible. Copy chunks must not cross either guest-slot or local-page boundaries. Guest stalls are handled by carrier changes, so bad timeout logic can cause host packet drops or prolonged buffering. Packets may contain foreign pages from other domains, making expiry purging important for grant-reference pressure. Response indices and copy batch indices are coupled; errors must update the response matching the original request slot.

## Test/Build Signals
Useful signals include packets delivered to netfront, `tx_bytes/tx_packets` accounting on backend queues, frontend reception of GSO/hash/XDP extras, carrier-off logs for guest RX stalls and carrier-on logs on recovery, RX queue stop/wake behavior under pressure, dropped packet accounting after drain timeout, and successful behavior with copy batch sizes above `COPY_BATCH_SIZE`.
