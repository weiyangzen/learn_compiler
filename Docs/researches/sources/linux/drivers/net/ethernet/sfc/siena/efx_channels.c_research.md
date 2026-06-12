# Research: sources/linux/drivers/net/ethernet/sfc/siena/efx_channels.c

## Purpose
`efx_channels.c` manages Siena interrupt selection, channel allocation, event queues, NAPI polling, RX/TX queue resource setup, XDP TX queue mapping, channel reallocation, and channel start/stop.

## Important APIs/data structures
Public functions include `efx_siena_probe_interrupts()`, `efx_siena_remove_interrupts()`, `efx_siena_enable_interrupts()`, `efx_siena_disable_interrupts()`, interrupt affinity helpers, event queue start/stop, channel init/probe/remove/fini/start/stop, `efx_siena_realloc_channels()`, `efx_siena_set_channels()`, and NAPI init/fini.

Important state lives in `struct efx_nic`, `struct efx_channel`, `struct efx_tx_queue`, and `struct efx_rx_queue`. The file defines global module parameters `efx_siena_interrupt_mode`, `efx_siena_rss_cpus`, adaptive IRQ thresholds, and `efx_default_channel_type`.

## Control flow
Interrupt probing starts with MSI-X if allowed, computes desired parallelism from RSS CPU settings and online CPUs, allocates normal/extra/XDP channels, and falls back to MSI or legacy interrupts as required. It then assigns extra channel types and calculates `rss_spread`.

Channel probing allocates event queues plus TX/RX queues, in reverse channel order to keep buffer-table layout stable for extra channels. Starting interrupts initializes event queues, enables NAPI, acknowledges event read pointers, and switches MCDI to event mode; disabling reverses this and flushes async MCDI. Starting channels initializes TX/RX DMA queues and pushes RX descriptors; stopping disables refill, drains NAPI, flushes DMA queues, and finalizes queues.

NAPI polling calls `efx_nic_process_eventq()`, flushes assembled RX packets, refills RX descriptors, completes BQL accounting for TX queues, delivers the RX skb list, optionally adjusts adaptive IRQ moderation, handles RFS expiry, and acknowledges the event queue when polling completes.

## Dependencies
The file depends on `net_driver.h`, `efx_channels.h`, `efx.h`, `efx_common.h`, TX/RX common helpers, `nic.h`, `sriov.h`, `workarounds.h`, Linux module, filter, PCI MSI/MSI-X, CPU topology, IRQ affinity, NAPI, and XDP flush APIs.

## Integration points
`efx.c` calls interrupt and channel setup during probe and teardown during remove. `efx_common.c` starts/stops channels as part of the datapath and resets. Ettool ring changes call `efx_siena_realloc_channels()`. RX/TX queue helpers from other Siena files supply the actual DMA queue operations.

## Risks
Fallback between MSI-X, MSI, and legacy changes channel counts and XDP queue modes, so code using channel indexes must honor `n_channels`, `tx_channel_offset`, and `xdp_channel_offset`. Channel reallocation swaps live channel structures and must roll back cleanly on allocation/probe failure. Event queue enable/disable uses memory barriers and interrupt synchronization; ordering mistakes can race with NAPI or MCDI completions. XDP borrowed/shared/dedicated modes can affect performance and queue mapping correctness.

## Test/build signals
Build signals include successful compilation under SMP/non-SMP, RFS/non-RFS, and SR-IOV/non-SR-IOV configs. Runtime signals include selected interrupt mode, IRQ affinity hints, number of RX/TX queues reported by netdev, NAPI RX/TX traffic, ethtool ring resize success, XDP_TX/XDP_REDIRECT behavior, and absence of queue flush or interrupt restart errors.
