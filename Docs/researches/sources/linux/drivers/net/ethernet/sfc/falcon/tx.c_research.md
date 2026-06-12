# Research: sources/linux/drivers/net/ethernet/sfc/falcon/tx.c

## Purpose
Implements the Falcon driver's TX data path: SKB-to-descriptor mapping, copy-buffer handling for short/coalesced packets, hardware push behavior, queue stop/wake logic, completion processing, traffic-class setup, and TX queue lifecycle.

## Important APIs/data structures
- `ef4_enqueue_skb()` maps or copies an SKB into an `ef4_tx_queue` and pushes descriptors to hardware.
- `ef4_hard_start_xmit()` is the netdev transmit entry point and selects normal, offload, or high-priority TX queues.
- `ef4_xmit_done()` handles hardware TX completion events, unmaps DMA, consumes SKBs, updates BQL, and wakes stopped netdev queues.
- `ef4_setup_tc()` configures mqprio traffic classes and initializes high-priority queues when needed.
- `ef4_probe_tx_queue()`, `ef4_init_tx_queue()`, `ef4_fini_tx_queue()`, and `ef4_remove_tx_queue()` manage TX queue resources.

## Control flow
Transmit starts in `ef4_hard_start_xmit()`, which uses SKB queue mapping and checksum state to choose a queue. `ef4_enqueue_skb()` copies short packets or small fragmented packets into a per-queue copy buffer, otherwise DMA-maps header and fragments with `ef4_tx_map_data()`. Fragment mappings may be split into multiple descriptors by `tx_limit_len()`, and the final descriptor owns unmapping plus SKB completion.

After descriptor construction, the queue updates BQL, pushes descriptors immediately unless `xmit_more` allows batching, and ensures a partner queue with pending `xmit_more` packets is also pushed. Queue stop logic considers both partner queues exposed as one netdev queue, stops before reading fresh completion state to avoid lost wakeups, and restarts if fill is actually below threshold.

Completion walks from `read_count` to the completed index, rejects spurious empty completions by scheduling TX skip reset, unmaps DMA, consumes completed SKBs, updates completion counters, and wakes the netdev queue when combined partner fill falls below wake threshold.

## Dependencies
- Linux networking, DMA, BQL, SKB fragment, and netdev TX queue APIs.
- Driver internals from `net_driver.h`, `efx.h`, `io.h`, `nic.h`, `tx.h`, and `workarounds.h`.
- NIC-type hooks for descriptor limits and hardware ring operations: `tx_limit_len`, `ef4_nic_probe_tx()`, `ef4_nic_init_tx()`, `ef4_nic_push_buffers()`, and `ef4_nic_remove_tx()`.
- Workaround macros `EF4_WORKAROUND_15592()` and `EF4_WORKAROUND_5391()` influence minimum TX size and descriptor budget.

## Integration points
- Loopback self-tests call `ef4_enqueue_skb()` directly while holding the netdev TX lock to force traffic onto specific queues.
- Traffic-class setup maps kernel netdev traffic classes onto normal/high-priority Falcon queues.
- Completion integrates with netdev BQL through `netdev_tx_sent_queue()`, `netdev_tx_completed_queue()` via completion accounting, and queue stop/wake APIs.

## Risks
- DMA mapping error unwind relies on `insert_count` returning to `write_count` and descriptors without SKB ownership during unwind.
- Queue stop/wake ordering is memory-barrier sensitive; races can leave a queue stopped with no future completions to wake it.
- Partner queue batching under `netdev_xmit_more()` must be pushed to avoid watchdog timeouts.
- The code warns on GSO SKBs and has no active TSO path here, but `ef4_tx_max_skb_descs()` still preserves a conservative legacy bound.
- Spurious completions trigger reset recovery, so descriptor `len` and option-buffer flags must be maintained precisely.

## Test/build signals
- Build depends on kernel TX APIs, DMA APIs, mqprio offload support, and Falcon queue constants.
- Runtime signals include TX completion logs, `merge_events`, `pkts_compl`, `bytes_compl`, `cb_packets`, queue stop/wake behavior, and reset scheduling on bad completions.
- Loopback self-tests provide functional TX/RX validation across queue types.
