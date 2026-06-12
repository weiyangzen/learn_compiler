# Research: sources/linux/drivers/net/ethernet/ibm/ibmvnic.c

## Purpose
`ibmvnic.c` implements the IBM System i/p virtual NIC netdevice driver for Linux partitions using the VIO logical LAN interface. It owns the runtime driver behavior: VIO probe/remove, CRQ and sub-CRQ registration, protocol negotiation with the VIOS partner, long-term DMA buffer management, TX/RX queue operation, NAPI receive processing, failover and mobility reset recovery, ethtool operations, statistics, CPU hotplug IRQ affinity, and module registration.

## Important APIs/Data Structures
- `struct ibmvnic_adapter` is the private netdevice state shared across all paths. The implementation updates its CRQ queues, active TX/RX sub-CRQs, NAPI array, long-term buffer pools, capability fields, completions, reset queue, state enum, and tunable requests.
- `union ibmvnic_crq` is used for control-plane protocol messages sent through `ibmvnic_send_crq()`, including initialization, version exchange, capability query/request, login, link state, map/unmap, VPD, statistics, MAC, multicast, and offload commands.
- `union sub_crq` carries data-plane descriptors for TX submissions, TX completions, RX buffer adds, RX completions, and header-extension records. `send_subcrq_indirect()` and `send_subcrq_direct()` deliver descriptors to the hypervisor.
- `struct ibmvnic_sub_crq_queue` wraps each sub-CRQ ring, IRQ mapping, VIOS queue handle, indirect descriptor array, queue indices, affinity mask, and usage counter.
- `struct ibmvnic_rx_pool`, `struct ibmvnic_tx_pool`, `struct ibmvnic_ltb_set`, and `struct ibmvnic_long_term_buff` implement reusable, DMA-coherent long-term buffers. RX and TX SKBs are copied into these pre-mapped regions instead of being mapped per packet.
- `struct net_device_ops ibmvnic_netdev_ops` binds Linux networking callbacks to `ibmvnic_open()`, `ibmvnic_close()`, `ibmvnic_xmit()`, multicast and MAC updates, stats, TX timeout, MTU change, and feature checks.
- `struct ethtool_ops ibmvnic_ethtool_ops` exposes driver info, link status, ring/channel configuration, and hardware plus per-queue statistics.
- `struct vio_driver ibmvnic_driver` binds the driver to VIO devices with `{ "network", "IBM,vnic" }`.

## Control Flow
- Module load registers CPU hotplug states and the VIO driver in `ibmvnic_module_init()`. Unload unregisters the VIO driver and hotplug states.
- Probe reads the VIO MAC attribute, allocates an `alloc_etherdev_mq()` netdevice, initializes locks/completions/work items, registers the CRQ, runs the CRQ initialization handshake, initializes statistics buffers and DMA token, creates the `failover` sysfs attribute, registers the netdevice, and installs CPU hotplug notifier nodes.
- CRQ setup uses `init_crq_queue()` to allocate/map a page, register it with `H_REG_CRQ`, request the VIO IRQ, enable interrupts, and schedule the tasklet to drain any queued CRQs. `ibmvnic_tasklet()` loops through valid CRQ entries and dispatches them through `ibmvnic_handle_crq()`.
- Initialization negotiates with the VIOS partner through CRQ init, version exchange, `send_query_cap()`, `send_request_cap()`, IP offload query/control, sub-CRQ setup, and login. The login response supplies TX/RX sub-CRQ handles and RX buffer sizing.
- Open calls `ibmvnic_login()` and `init_resources()` unless resources are already retained from a closed state, then replenishes RX pools, enables NAPI and sub-CRQ interrupts, sets logical link up, activates TX queues under RCU, starts netdev queues, and schedules NAPI when reopening.
- TX in `ibmvnic_xmit()` selects a normal or TSO pool, reserves a free buffer, copies skb data into a long-term buffer, builds a TX descriptor and optional header descriptors, flushes descriptors directly or indirectly, updates queue accounting, and stops the subqueue when the sub-CRQ is full. TX completions are processed by `ibmvnic_complete_tx()` from the TX sub-CRQ IRQ.
- RX uses `replenish_rx_pool()` to allocate or reuse SKBs, associate them with long-term buffer offsets, and send RX buffer-add descriptors. `ibmvnic_poll()` drains RX completion descriptors under NAPI, copies received bytes from the long-term buffer into the SKB, restores VLAN tags if firmware stripped them, marks checksum status, passes packets to GRO, updates stats, and replenishes low pools.
- Reset handling queues `struct ibmvnic_rwi` items via `ibmvnic_reset()`. `__ibmvnic_reset()` serializes reset work, then runs passive init, normal reset, or hard reset paths. Reset code shuts down link/queues, reinitializes CRQ and sub-CRQs as needed, relogs in, reuses or reallocates resources based on changed queue/MTU parameters, and reopens when the pre-reset state required it.
- Remove moves the adapter to removing state, flushes reset work, unregisters the netdevice, releases resources/pools/sub-CRQs/CRQ/statistics, removes sysfs state, destroys locks, and frees the netdevice.

## Dependencies
- Linux networking core: `net_device`, `net_device_ops`, NAPI, SKB helpers, queue mapping, GRO, VLAN helpers, ethtool, rtnl locking, carrier state, and per-queue DQL helpers.
- PowerPC VIO and hypervisor interfaces: `struct vio_dev`, `vio_register_driver()`, `vio_enable_interrupts()`, `vio_get_attribute()`, `plpar_hcall*()`, CRQ/sCRQ hcalls, XICS/XIVE interrupt details, IOMMU accounting, and firmware feature checks.
- DMA APIs: coherent allocation for long-term buffers and indirect descriptor arrays, single mappings for CRQ pages, login buffers, VPD, stats, and offload buffers.
- Kernel concurrency infrastructure: tasklets for CRQ processing, workqueues for resets, delayed work, completions for firmware command synchronization, mutexes, spinlocks, RCU, atomics, CPU hotplug callbacks, IRQ mapping/request/free, and cpumask affinity hints.
- Local protocol and state definitions from `ibmvnic.h`.

## Integration Points
- Exposes a standard Ethernet interface through `register_netdev()` and Linux netdevice callbacks.
- Integrates with IBM Power VIO by registering a `vio_driver` and using hypervisor CRQ/sub-CRQ hcalls as the device transport.
- Negotiates capabilities with VIOS and reflects them into Linux-visible MTU limits, queue counts, VLAN insertion, checksum/GSO features, ring sizes, channels, link state, and firmware version.
- Provides a writable `failover` device attribute that triggers VIO failover through `H_VIOCTL` or falls back to a driver failover reset.
- Hooks ethtool for link settings, stats, ring and channel resizing; channel/ring/MTU changes are converted into `VNIC_RESET_CHANGE_PARAM`.
- CPU hotplug callbacks recalculate IRQ affinity for active TX/RX sub-CRQs.

## Risks
- Reset, failover, mobility, open/close, and CRQ transport events interact heavily. Incorrect state transitions or locking can leave the device down, leak queued reset work, or reopen with stale resources.
- Long-term buffer reuse intentionally retains DMA allocations across some communication failures; map-id bitmap handling and unmap exceptions must stay consistent to avoid stale VIOS mappings or local leaks.
- The driver copies every TX/RX packet through long-term buffers. Buffer sizing, alignment, pool free maps, and SKB lifetime accounting are critical for avoiding stalls, data corruption, or double frees.
- CRQ/sCRQ descriptors are firmware-visible wire formats with endian conversions and memory barriers. Missing barriers or incorrect 24-bit length handling can break communication on some platforms.
- Queue count and ring-size negotiation can return partial success. Retry logic must keep `running_cap_crqs`, requested values, and fallback tunables coherent.
- The TX path uses RCU-protected `tx_queues_active` to coordinate with resets; wake/stop ordering is sensitive around completions and queue cleanup.
- Platform quirks are encoded in fallback behavior, such as reducing indirect descriptor count on `H_PARAMETER`, special LPM interrupt EOI handling, small-packet padding, and GSO feature filtering.

## Test/Build Signals
- Build coverage requires the IBM VNIC driver's Kconfig symbol and PowerPC VIO environment; this file depends on architecture-specific headers and hypervisor calls.
- Useful compile signals include all netdev, ethtool, VIO, DMA, CPU hotplug, and interrupt APIs resolving for the target architecture.
- Runtime smoke signals include successful VIO probe, `ibmvnic registered`, CRQ init/version/capability negotiation logs, netdevice registration, link carrier changes, and successful open/close.
- Functional tests should cover login retries, passive init when the partner is initially unavailable, failover and partition migration resets, MTU/ring/channel changes, TX timeout reset, multicast and MAC updates, VPD retrieval, ethtool stats, RX replenishment under memory pressure, and TX/RX traffic with checksum, VLAN, and GSO paths.
