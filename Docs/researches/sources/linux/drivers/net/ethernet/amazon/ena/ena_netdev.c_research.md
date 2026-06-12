# Research: sources/linux/drivers/net/ethernet/amazon/ena/ena_netdev.c

## Purpose
`ena_netdev.c` is the primary Linux netdev and PCI driver implementation for Amazon ENA. It handles device probe/remove, admin initialization, queue sizing and creation, TX/RX datapaths, NAPI/MSI-X interrupts, reset/watchdog recovery, RSS defaults, offload feature setup, power management, AENQ event handling, and netdev operations.

## Important APIs/data structures
The file operates on `struct ena_adapter`, `struct ena_ring`, `struct ena_tx_buffer`, `struct ena_rx_buffer`, `struct ena_napi`, and stats structures declared in `ena_netdev.h`. It registers `ena_pci_driver`, netdev ops including open/close/start_xmit/tx_timeout/change_mtu/BPF/XDP xmit, and AENQ handlers for link change, notifications, and keep alive.

Important exported or cross-file functions include `ena_xmit_common()`, `ena_init_io_rings()`, TX resource/queue range helpers, `ena_unmap_tx_buff()`, `ena_down()`, `ena_up()`, `ena_update_queue_params()`, `ena_update_queue_count()`, `ena_set_rx_copybreak()`, `ena_destroy_device()`, `ena_restore_device()`, `handle_invalid_req_id()`, `ena_unmask_interrupt()`, and `ena_update_ring_numa_node()`.

## Control flow
Probe allocates netdev/devlink/ENA communication state, maps PCI BARs, initializes the ENA device through admin queues, configures features and RSS, enables MSI-X/admin interrupts, sets netdev features and ops, registers the netdev, initializes timers/work, debugfs, PHC, and devlink state.

Opening the interface calls `ena_up()`: setup IO interrupt metadata, initialize NAPI, request IO IRQs, create TX/RX and optional XDP queues with ring-size backoff on memory pressure, configure RSS, set MTU, refill RX buffers, start TX queues, enable NAPI, mark device up, unmask interrupts, and schedule NAPI.

TX maps skbs in `ena_start_xmit()`, handles LLQ push headers, prepares checksum/TSO metadata through `ena_tx_csum()`, sends descriptors through `ena_xmit_common()`, updates netdev TX accounting, stops/wakes queues based on SQ space, timestamps the skb, and rings doorbells when required. TX completions are cleaned by `ena_clean_tx_irq()`, which validates request ids, unmaps DMA, frees skbs, acknowledges completions, and wakes stopped queues.

RX allocates DMA pages, posts descriptors, polls completions with `ena_com_rx_pkt()`, optionally runs XDP, builds skbs, sets checksum and RSS hash state, submits packets through GRO, updates stats, refills RX buffers, and flushes XDP redirects. Descriptor or request id errors trigger reset reasons.

Reset/watchdog flow is timer-driven. The timer checks keep alive, admin queue state, missing TX completions, missing interrupts, and empty RX rings. If reset is triggered, workqueue context calls `ena_destroy_device()` and `ena_restore_device()` under RTNL.

## Dependencies
This file depends on Linux PCI, netdevice, NAPI, DMA mapping, MSI-X, timers/workqueues, XDP, NUMA, ethtool-visible features, and module infrastructure. ENA-specific dependencies include `ena_com` admin/IO APIs, descriptor helpers from `ena_eth_com.h`, PCI IDs from `ena_pci_id_tbl.h`, XDP helpers from `ena_xdp.h`, PHC helpers from `ena_phc.h`, and devlink/debugfs support headers.

## Integration points
It is the integration center for ENA. `ena_ethtool.c` calls into queue and tunable reconfiguration helpers. `ena_xdp.c` shares TX queue creation, TX submission, TX unmapping, and ring initialization. `ena_phc.c` is initialized and destroyed from device lifecycle paths. The PCI ID table selects this driver for Amazon ENA devices. The lower ENA communication layer owns admin queues, IO queue creation, descriptor preparation, RSS, interrupt moderation, and PHC device commands.

## Risks
Datapath correctness depends on DMA mapping/unmapping symmetry, request-id ring discipline, queue-space accounting, and memory barriers around queue stop/wake and completion visibility. Reset paths are broad and run across timer, workqueue, RTNL, PM, close, remove, and shutdown flows; flag ordering matters. RX page reuse, XDP forwarding, and skb construction must not double-free or reuse pages still owned by XDP/TX. Ring-size backoff can leave live rings smaller than requested, so reporting and future reconfiguration must use actual ring state carefully. Missing interrupt and missing completion detection can cause resets if NAPI state or timestamp updates regress.

## Test/build signals
Build signal is `CONFIG_ENA_ETHERNET` compiling with current PCI/netdev/XDP APIs. Runtime signals include successful probe and netdev registration, carrier changes from AENQ, traffic over multiple queues, checksum/TSO/RSS offload behavior, XDP attach/detach and redirect/TX, ethtool queue/ring/channel operations, suspend/resume, remove/shutdown, PHC init where supported, no DMA mapping leaks, and no unexpected reset reasons under normal load.
