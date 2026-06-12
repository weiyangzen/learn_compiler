# Research: sources/linux/drivers/net/ethernet/sun/cassini.c

## Purpose

`cassini.c` is the Linux PCI Ethernet driver for Sun Cassini, Cassini+, and National Semiconductor Saturn Gigabit Ethernet controllers. It registers a `pci_driver`, creates a `net_device`, drives the chip's MAC, DMA engines, PHY/PCS link negotiation, RX/TX descriptor rings, interrupt/NAPI service, ethtool reporting, MII ioctls, suspend/resume, and reset recovery.

The driver is built around Cassini-specific hardware capabilities: four TX rings, page-based RX descriptor rings with separate completion rings, optional Cassini+ extended register layout, GMII/MII copper or PCS/SerDes fiber links, hardware checksum support on supported revisions, jumbo-capable RX pages, and a firmware-programmed header parser. RX data is intentionally page backed: the driver copies enough header bytes into the skb linear area for the networking stack, then attaches page fragments for larger payloads.

## Important APIs and Data Structures

- Module and PCI registration:
  - `cas_pci_tbl` matches `PCI_VENDOR_ID_SUN/PCI_DEVICE_ID_SUN_CASSINI` and `PCI_VENDOR_ID_NS/PCI_DEVICE_ID_NS_SATURN`.
  - `cas_driver` wires `.probe = cas_init_one`, `.remove = cas_remove_one`, and PM callbacks.
  - `cas_init()` computes `link_transition_timeout` from the `linkdown_timeout` module parameter and calls `pci_register_driver()`.

- Netdev API:
  - `cas_netdev_ops` exposes `cas_open`, `cas_close`, `cas_start_xmit`, `cas_get_stats`, `cas_set_multicast`, `cas_ioctl`, `cas_tx_timeout`, and `cas_change_mtu`.
  - `cas_ethtool_ops` exposes driver info, link settings, nway reset, message level, register dump, and private stats.
  - `netif_napi_add()` installs `cas_poll()` when `USE_NAPI` is enabled.

- Driver-private state:
  - `struct cas` is allocated as the `net_device` private area and owns the PCI device pointer, mapped MMIO base, DMA coherent init block, descriptor pointers, RX page arrays, TX skb arrays, locks, timer, reset work item, link state, feature flags, statistics, and PM state.
  - `struct cas_init_block` is a coherent DMA block containing TX descriptors, RX descriptors, RX completion descriptors, and TX completion writeback storage.
  - `struct cas_tx_desc` describes TX DMA buffers and checksum/offload control.
  - `struct cas_rx_desc` posts RX page DMA buffers with Cassini RX index metadata.
  - `struct cas_rx_comp` is the hardware-owned RX completion record consumed by `cas_rx_ringN()`.
  - `cas_page_t` wraps an allocated RX page, DMA address, list node, and optional usage accounting.

- Ring and buffer state:
  - `cp->tx_old[]` / `cp->tx_new[]` are TX consumer/producer indices per ring.
  - `cp->rx_old[]`, `cp->rx_last[]`, `cp->rx_cur[]`, and `cp->rx_new[]` track RX descriptor and completion ownership.
  - `cp->rx_pages[ring][index]` maps hardware RX indices to page wrappers.
  - `cp->rx_spare_list` and `cp->rx_inuse_list` support page replacement when an skb fragment still references an RX page.
  - `cp->rx_flows[]` batches hardware parser flow completions until a release marker appears.

- Link and hardware flags:
  - `cp->cas_flags` records revision-specific behavior such as `CAS_FLAG_REG_PLUS`, `CAS_FLAG_TARGET_ABORT`, `CAS_FLAG_NO_HW_CSUM`, `CAS_FLAG_SATURN`, and `CAS_FLAG_1000MB_CAP`.
  - `cp->phy_type`, `cp->phy_addr`, and `cp->phy_id` select MII/GMII versus PCS/SerDes operation.
  - `cp->lstate`, `cp->link_cntl`, `cp->link_transition`, and timer counters drive autonegotiation/fallback/reset behavior.

## Control Flow

### Probe and Initialization

`cas_init_one()` performs the complete device bring-up path. It enables the PCI function, validates BAR0 memory resources, allocates an Ethernet netdev, requests PCI regions, enables bus mastering and MWI, optionally tweaks an Intel 31154 bridge, configures a 64-bit coherent DMA mask, initializes locks/timer/work items, maps MMIO with `pci_iomap()`, saves PCI state, classifies chip revision in `cas_check_pci_invariants()`, hard-resets the device, performs a base reset, and discovers invariants in `cas_check_invariants()`.

`cas_check_invariants()` selects RX page size/order, reads FIFO sizing, extracts MAC address and PHY hints from expansion ROM VPD via `cas_get_vpd_info()`, probes MII PHY addresses when needed, and marks gigabit capability. Saturn devices may load PHY firmware from `sun/cassini.bin` using `request_firmware()` and later program it through MII registers.

After coherent descriptor memory is allocated, the probe path initializes descriptor pointers, RX flow queues, netdev ops, ethtool ops, feature bits, MTU bounds, and NAPI. `register_netdev()` publishes the device. Finally the driver starts a hardware-running baseline by resetting entropy/PHY state and beginning autonegotiation.

### Open and Close

`cas_open()` serializes against PM with `pm_mutex`. If hardware was stopped, it resets the chip and marks it running. It allocates per-ring tiny TX buffers for target-abort workarounds, allocates RX page descriptors, initializes and fills the spare RX page pool, requests the shared IRQ, enables NAPI, cleans rings, initializes hardware, marks the device opened, and starts the netdev queue.

`cas_close()` disables NAPI, takes `pm_mutex`, stops the queue, clears `opened`, resets hardware, reinitializes PHY/autoneg state, cleans rings, frees IRQ, spare pages, RX descriptors, and tiny TX buffers.

### TX Path

`cas_start_xmit()` pads frames to the current minimum frame size and dispatches skbs round-robin across four TX rings. `cas_xmit_tx_ringN()` holds the selected ring lock, verifies descriptor space, builds checksum-offload control when `CHECKSUM_PARTIAL` is set, DMA-maps the skb linear data and fragments, emits descriptors through `cas_write_txd()`, applies the target-abort tiny-buffer split workaround when necessary, updates `tx_new`, stops the queue if low on descriptors, and kicks hardware via `REG_TX_KICKN()`.

TX completion is serviced from interrupts or NAPI through `cas_tx()`, which reads the completion writeback state and calls `cas_tx_ringN()` for each ring. `cas_tx_ringN()` unmaps all DMA segments for completed skbs, handles tiny-buffer slots, updates per-ring stats, frees skbs with `dev_consume_skb_irq()`, advances `tx_old`, and wakes the netdev queue when enough descriptors are available.

### RX Path

RX pages are allocated with `cas_page_alloc()` and posted in `cas_clean_rxds()`, `cas_post_page()`, or `cas_post_rxds_ringN()`. The hardware writes completion records into completion rings. `cas_rx_ringN()` reads completion words, ignores hardware-owned or not-yet-cleared entries, records length/CRC errors, constructs an skb with `cas_rx_process_pkt()`, delivers it immediately through `netif_rx()` for normal packets, or queues it in `cp->rx_flows[]` until a flow release bit appears.

`cas_rx_process_pkt()` handles small, large, split, and jumbo packets. It copies the header or small packet into skb linear storage, attaches page fragments for larger payloads, synchronizes DMA ranges around CPU access, accounts for FCS when half-duplex checksum workarounds keep CRC bytes, and sets `CHECKSUM_COMPLETE` for IPv4 packets using the hardware-provided checksum.

After each completion, `cas_rx_ringN()` returns released header/data/next pages to descriptor rings with `cas_post_page()`. If a page is still referenced by the networking stack, `cas_page_swap()` replaces it from the spare pool and moves the old page to `rx_inuse_list`. `cas_spare_recover()` later reclaims pages whose refcount drops to the driver's sole reference.

### Interrupts, NAPI, and Reset Work

`cas_interrupt()` is the primary IRQ handler. It checks shared IRQ status, handles TX completion, masks interrupts and schedules NAPI for RX work, then dispatches remaining events to `cas_handle_irq()`. The Cassini+ alternate interrupt handlers are compiled only when the corresponding `USE_PCI_INT*` macros are enabled. `cas_poll()` handles TX completion, processes RX rings with budgeted credits, services housekeeping events, completes NAPI, and unmasks interrupts when the budget is not exhausted.

Abnormal events are centralized in `cas_abnormal_irq()`. RX tag/length errors, PCS/MIF link events, MAC error interrupts, and PCI error interrupts can request a full reset by incrementing atomic reset counters and scheduling `cas_reset_task()`. `cas_tx_timeout()` also dumps hardware state and schedules a full reset.

`cas_reset_task()` detaches the netdev, takes all locks, recovers spare pages, optionally resets/reinitializes hardware and rings for full or MTU resets, then reattaches the device and decrements pending counters. `cas_link_timer()` periodically collects entropy when enabled, retries deferred RX descriptor posting, polls MII or PCS link state, applies link-down reset workarounds, detects TX state-machine stalls, and schedules reset work when needed.

### Link Handling

MII access is provided by `cas_phy_read()` and `cas_phy_write()` through the MIF frame register. `cas_phy_init()` configures copper PHYs or SerDes PCS, including vendor-specific Lucent/Broadcom/Saturn workarounds and Saturn firmware loading. `cas_begin_auto_negotiation()` applies requested link settings and starts autonegotiation or forced mode.

`cas_mii_link_check()` and `cas_pcs_link_check()` transition between `link_down`, `link_aneg`, forced fallback states, and `link_up`. When link comes up, `cas_set_link_modes()` reads negotiated duplex/speed/pause state, programs MAC XIF/TX/RX configuration, sets FCS stripping or CRC retention for checksum workarounds, configures pause frame behavior, enables carrier, and starts DMA.

## Dependencies

- Linux PCI APIs: `pci_enable_device()`, `pci_request_regions()`, `pci_set_master()`, `pci_iomap()`, PCI config accessors, `pci_register_driver()`, and power-management helpers.
- Linux netdevice APIs: `alloc_etherdev()`, `register_netdev()`, `netif_*()` queue/carrier/device operations, NAPI, netpoll, `eth_type_trans()`, multicast list iteration, and address validation helpers.
- DMA APIs: `dma_set_mask_and_coherent()`, `dma_alloc_coherent()`, `dma_map_page()`, `skb_frag_dma_map()`, `dma_sync_single_for_cpu()`, `dma_sync_single_for_device()`, and DMA unmap/free calls.
- SKB APIs: skb allocation, padding, fragment attachment/refcounting, flow queues, checksum metadata, and skb consume/free helpers.
- PHY/MII/ethtool APIs: MII register definitions, `if_mii()`, ethtool link settings conversion, ethtool stats/register hooks, and MII ioctl commands.
- Firmware API: `request_firmware()` and `release_firmware()` for `sun/cassini.bin` on National Semiconductor DP83065 Saturn PHYs.
- Hardware definitions from `cassini.h`: register offsets, bit fields, ring sizes, descriptor formats, parser firmware arrays, feature flags, and helper macros such as `CAS_BASE()` and `CAS_VAL()`.

## Integration Points

- Kernel module loading exposes parameters `cassini_debug`, `link_mode`, and `linkdown_timeout`.
- PCI core binds matched devices to `cas_init_one()` and calls `cas_remove_one()` on removal.
- Network stack enters through netdev ops for open/stop/xmit/MTU/multicast/ioctl/stats and receives packets via `netif_rx()`.
- Ethtool integrates through `cas_ethtool_ops` for diagnostics, link settings, message levels, register snapshots, and driver-specific stats.
- Suspend/resume calls `cas_suspend()` and `cas_resume()`, which coordinate with `pm_mutex`, netdev detach/attach, reset, ring cleanup, and hardware restart.
- Timer/workqueue integration provides asynchronous link polling, spare buffer recovery, and reset handling outside hard IRQ context.
- Firmware loading integrates with the kernel firmware search path and requires `sun/cassini.bin` for the Saturn DP83065 workaround.

## Risks

- RX page lifetime is subtle. The driver depends on page refcounts to decide whether a page can be recycled or must be replaced; mistakes can cause data corruption, leaks, or use-after-free in skb fragments.
- Reset scheduling uses multiple atomic counters plus one aggregate pending counter. Lost or imbalanced increments/decrements could leave shutdown spinning or skip required recovery.
- Lock ordering is broad: `cp->lock` plus all TX ring locks are acquired together by `cas_lock_all_save()`, while RX spare/in-use locks and stats locks are used in nested paths. Any future changes must preserve ordering.
- Hardware-specific workarounds are revision-sensitive. Target-abort tiny buffers, Cassini+ register handling, PCS link-down resets, half-duplex CRC retention, and Saturn PHY firmware are easy to break when simplifying common paths.
- `cas_start_xmit()` uses a static round-robin ring hint shared across devices and CPUs; it is documented as only a hint, but it is not per-device.
- Descriptor-space accounting must include skb fragments and tiny-buffer workaround descriptors. Underestimating descriptor consumption can wedge TX or trigger the "ring full when queue awake" path.
- RX completion processing performs DMA sync and page-fragment accounting across split packets. Bad length/offset interpretation can overrun a page or attach incorrect data.
- `cas_get_stats()` collates and clears per-ring and MAC hardware counters, so concurrent callers and interrupt updates rely on stat locks for consistency.
- The probe error path returns `-ENODEV` at the final label even when earlier failures stored more specific `err` values, which can hide the precise reason from callers.

## Test and Build Signals

- Build coverage should compile this file as part of the Linux `drivers/net/ethernet/sun` subtree with the matching `cassini.h` definitions and kernel configuration options for PCI, netdev, ethtool, DMA, firmware loading, and optional NAPI/netpoll.
- Useful compile-time signal includes warnings around legacy ethtool constants, skb fragment APIs, DMA mapping API use, timer/workqueue APIs, and PM callback signatures.
- Runtime probe signal: module load should print the driver version once, register a `Sun Cassini` or `Sun Cassini+` netdev, map MMIO, allocate coherent descriptor memory, discover a valid MAC address, and report copper/fiber mode and IRQ.
- Open/close signal: `ip link set dev <iface> up/down` should allocate/free RX pages, request/free IRQ, enable/disable NAPI, start/stop the queue, and not leak DMA mappings or pages.
- Datapath signal: TX traffic should complete through `cas_tx_ringN()`, RX traffic should produce packets with valid checksum metadata, and jumbo/fragmented traffic should exercise page-frag RX paths.
- Link signal: ethtool autonegotiation changes should call `cas_begin_auto_negotiation()`, transition carrier state, and report link through `cas_get_link_ksettings()`.
- Error/recovery signal: TX timeout, PCI error interrupts, RX descriptor starvation, and link-down PCS workarounds should schedule `cas_reset_task()` and return the interface to service without deadlock.
- Firmware signal for Saturn DP83065 devices: absence or bad length of `sun/cassini.bin` is logged, while a valid blob populates `cp->fw_data` and is written through PHY registers during PHY init.
