# Research: sources/linux/drivers/net/ethernet/intel/fm10k/fm10k_netdev.c

## Purpose

`fm10k_netdev.c` implements the Linux `net_device` surface for fm10k. It allocates and frees per-ring descriptor resources, opens and closes interfaces, adapts skb transmit input for fm10k hardware limits, manages VLAN/MAC filter requests through the mailbox queue, restores/reset receive filtering state, exposes stats and traffic-class setup, supports macvlan L2 forwarding acceleration, and allocates/configures the netdev object.

## Important APIs/data structures

- Resource setup/teardown: `fm10k_setup_tx_resources()`, `fm10k_setup_rx_resources()`, `fm10k_free_tx_resources()`, `fm10k_free_rx_resources()`, `fm10k_clean_all_tx_rings()`, and `fm10k_clean_all_rx_rings()`.
- Netdev lifecycle: `fm10k_open()` allocates descriptors and queue-vector IRQs, sets real queue counts, and calls `fm10k_up()`. `fm10k_close()` calls `fm10k_down()`, frees queue-vector IRQs, and releases descriptors.
- Tx entry: `fm10k_xmit_frame()` normalizes inline 802.1Q tags into hardware-accelerated VLAN tags, pads tiny frames to the device minimum, maps the skb queue to an active Tx ring, and calls `fm10k_xmit_frame_ring()`.
- Watchdog: `fm10k_tx_timeout()` distinguishes real hangs from false watchdog timeouts and calls `fm10k_tx_timeout_reset()` for real stalls.
- MAC/VLAN request queue: `fm10k_queue_vlan_request()`, `fm10k_queue_mac_request()`, and `fm10k_clear_macvlan_queue()` create and manage deferred switch-manager updates.
- Filter state: `fm10k_set_mac()`, `fm10k_set_rx_mode()`, `fm10k_restore_rx_state()`, and `fm10k_reset_rx_state()` synchronize unicast, multicast, VLAN, xcast, logical-port, and tunnel state.
- VLAN helpers: `fm10k_update_vid()`, `fm10k_find_next_vlan()`, `fm10k_clear_unused_vlans()`, and netdev VLAN add/kill wrappers.
- Traffic control: `fm10k_setup_tc()` and `__fm10k_setup_tc()` rebuild queueing and IRQ state for mqprio traffic classes.
- L2 acceleration: `fm10k_dfwd_add_station()` and `fm10k_dfwd_del_station()` allocate/maintain `struct fm10k_l2_accel`, program DGLORT mapping, and add/remove macvlan station rules.
- Netdev registration surface: `fm10k_netdev_ops` and `fm10k_alloc_netdev()`.

## Control flow

Opening a device allocates Tx descriptor rings, then Rx descriptor rings, requests queue-vector IRQs, computes the GLORT range assigned to the port, tells the network stack the realized Tx/Rx queue counts, and enters the PCI/hardware up path through `fm10k_up()`. Each error label unwinds the resources allocated so far.

Closing performs the reverse: `fm10k_down()` stops hardware and cleans rings, queue-vector IRQs are freed, then Tx and Rx descriptor allocations are released. Resource cleanup functions are defensive against partially initialized rings.

Transmit starts at `ndo_start_xmit` via `fm10k_xmit_frame()`. The function converts software-visible 802.1Q headers into hardware tag metadata when needed, pads frames smaller than the device's single-buffer minimum, wraps out-of-range queue mappings, and delegates descriptor work to `fm10k_xmit_frame_ring()` in `fm10k_main.c`.

Receive filter changes are mostly deferred through `macvlan_requests`. VLAN and MAC operations allocate request objects with atomic GFP constraints, append them under `macvlan_lock`, and schedule the delayed MAC/VLAN worker in `fm10k_pci.c`. `fm10k_set_rx_mode()` recalculates xcast mode from netdev flags, updates promiscuous VLAN table state, and syncs UC/MC address lists while holding the mailbox lock.

Reset or up transitions call `fm10k_restore_rx_state()` to re-enable the logical port, queue VLAN/MAC table restoration, synchronize macvlan offload station addresses, restore xcast mode, and restore tunnel offload ports. Down transitions call `fm10k_reset_rx_state()` to wait for queued MAC/VLAN work, clear pending requests, disable logical port state if the host mailbox is ready, and unsync address lists.

Traffic-class changes close a running netdev, free mailbox IRQs and queueing, reset and set netdev TC metadata, reinitialize queueing and mailbox IRQs, reopen if necessary, and flag SWPRI mapping for service-task programming.

## Dependencies

- Linux netdev APIs: `net_device_ops`, `alloc_etherdev_mq()`, queue count setters, VLAN add/kill hooks, address list sync/unsync, stats64, mqprio setup, tunnel NIC offload tables, macvlan destination-filter support, and L2 forwarding offload hooks.
- Linux DMA/vmalloc APIs for descriptor and software ring allocations.
- fm10k datapath functions from `fm10k_main.c`: `fm10k_xmit_frame_ring()`, `fm10k_check_tx_hang()`, `fm10k_tx_timeout_reset()`.
- fm10k PCI/hardware functions from `fm10k_pci.c`: `fm10k_up()`, `fm10k_down()`, `fm10k_qv_request_irq()`, `fm10k_qv_free_irq()`, `fm10k_mbx_free_irq()`, and `fm10k_mbx_request_irq()`.
- Hardware operation callbacks through `hw->mac.ops`, including logical-port state, xcast mode, DGLORT map, and tunnel register programming.
- Mailbox locking and scheduling via `fm10k_mbx_lock()`, `fm10k_mbx_unlock()`, and `fm10k_macvlan_schedule()`.

## Integration points

- `fm10k_alloc_netdev()` is called by PCI probe in `fm10k_pci.c`; it installs `fm10k_netdev_ops`, ethtool ops, feature flags, UDP tunnel info, VLAN capabilities, MTU bounds, and default debug level.
- Open/close are called by the network stack and by PCI reset/suspend flows.
- MAC/VLAN requests are consumed by `fm10k_macvlan_task()` in `fm10k_pci.c`, which sends them over the mailbox.
- Rx GLORT/macvlan steering in `fm10k_main.c` consumes `interface->l2_accel` and per-ring `l2_accel` pointers maintained here.
- Tunnel port state configured here is used by Tx tunnel offload checks in `fm10k_main.c`.

## Risks

- MAC/VLAN request allocation is `GFP_ATOMIC` because callers may hold netdev address-list locks; changing allocation context can deadlock or sleep in atomic context.
- Filter programming is deferred through mailbox work; callers must tolerate eventual consistency and mailbox readiness checks.
- `fm10k_update_vid()` updates local bitmaps before queueing mailbox requests. Error paths can leave local state changed even when a later request fails.
- Traffic-class reconfiguration tears down and rebuilds queueing/IRQ state. Error paths detach the netdev and must not leak rings, IRQs, or MSI-X entries.
- L2 acceleration uses RCU pointer swaps and dynamically sized structures. Incorrect lifetime handling can expose freed macvlan acceleration tables to Rx.
- Hardware VLAN behavior assumes tags are represented in FTAG metadata rather than inline frames; transmit preprocessing must preserve packet semantics.

## Test/build signals

- Build signal: `fm10k_netdev_ops` must match current kernel `struct net_device_ops` fields used here.
- Runtime open/close signals: descriptor allocation failures log queue numbers; successful open should set real queue counts and allow `fm10k_up()` to start traffic.
- Filter/runtime signals: MAC/VLAN queue growth, mailbox busy behavior, VLAN add/remove errors, xcast mode transitions, and tunnel register writes are key validation points.
- Traffic-control signal: mqprio setup should rebuild queues and mailbox IRQs without leaving the device detached on success.
- No test or build commands were run for this research pass.
