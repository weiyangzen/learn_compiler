# Research: sources/linux/net/core/dev.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_c063f38ce713_0001: lines 1-10246
- chunk_572c6a263cf8_0002: lines 10247-13317

## Synthesized Findings

### chunk_c063f38ce713_0001 lines 1-10246

# Chunk Research: chunk_c063f38ce713_0001

Source path: `sources/linux/net/core/dev.c`  
Line range: 1-10246

## Scope and Role

This chunk contains the bulk of Linux's generic network-device core before the later XDP attach/unregister/statistics/allocation code. It establishes global packet-type registration, per-net device lookup tables, notifier chains, device open/close helpers, transmit queue selection and qdisc handoff, receive backlog/NAPI processing, generic XDP on skb receive, stacked-device adjacency graphs, offload extended stats, flag/MTU/MAC/carrier changes, and the first XDP state helpers.

The chunk is central plumbing for `struct net_device` and `struct sk_buff`. Most exported APIs are thin but lock-sensitive wrappers around per-device `netdev_ops`, per-net namespace lists, RCU-protected protocol handler lists, per-CPU `softnet_data`, qdisc state, and notifier chains.

## APIs and Exports

Major exported groups visible in this chunk:

- Packet protocol registration: `dev_add_pack()`, `__dev_remove_pack()`, `dev_remove_pack()`, backed by `ptype_base`, per-net/per-device `ptype_all`, and `ptype_specific` lists under `ptype_lock` plus RCU traversal.
- Device lookup and naming: `netdev_name_in_use()`, `__dev_get_by_name()`, `dev_get_by_name_rcu()`, `dev_get_by_name()`, `netdev_get_by_name()`, `__dev_get_by_index()`, `dev_get_by_index_rcu()`, `dev_get_by_index()`, `netdev_get_by_index()`, `netdev_get_by_index_lock()`, `netdev_xa_find_lock()`, `netdev_get_name()`, hardware-address lookup helpers, `dev_valid_name()`, `dev_alloc_name()`, `netif_change_name()`, alias setters/getters.
- Device lifecycle notifications and state changes: `netdev_features_change()`, `netif_state_change()`, `__netdev_notify_peers()`, `netdev_notify_peers()`, `netif_open()`, `netif_close_many()`, `netif_close()`, `register_netdevice_notifier*()`, `unregister_netdevice_notifier*()`, `call_netdevice_notifiers*()`.
- Queue and offload setup: XPS APIs (`__netif_set_xps_queue()`, `netif_set_xps_queue()` when configured), traffic-class helpers (`netdev_reset_tc()`, `netdev_set_tc_queue()`, `netdev_set_num_tc()`, subordinate channel helpers), queue count setters, TSO limit helpers, default RSS queue count.
- TX data path: `__netif_schedule()`, `netif_schedule_queue()`, `netif_tx_wake_queue()`, `dev_kfree_skb_irq_reason()`, `dev_kfree_skb_any_reason()`, `netif_device_detach()`, `netif_device_attach()`, checksum/offload helpers (`skb_checksum_help()`, `skb_crc32c_csum_help()`, `netdev_rx_csum_fault()`, `passthru_features_check()`, `netif_skb_features()`, `skb_csum_hwoffload_help()`), `validate_xmit_skb_list()`, `dev_loopback_xmit()`, queue selection helpers (`dev_pick_tx_zero()`, `sk_tx_queue_get()`, `netdev_pick_tx()`), `__dev_queue_xmit()`, `__dev_direct_xmit()`.
- RX/NAPI path: RPS/RFS static keys and helpers, `__netif_rx()`, `netif_rx()`, receive handler registration, `netif_receive_skb_core()`, `netif_receive_skb()`, `netif_receive_skb_list()`, backlog flushing, NAPI scheduling/completion/busy-poll/threaded APIs (`__napi_schedule()`, `napi_schedule_prep()`, `__napi_schedule_irqoff()`, `napi_complete_done()`, `napi_busy_loop()`, `netif_threaded_enable()`, `netif_queue_set_napi()`, `netif_enable_cpu_rmap()`, `netif_set_affinity_auto()`, `netif_napi_set_irq_locked()`, `netif_napi_add_weight_locked()`, `napi_disable*()`, `napi_enable*()`, `__netif_napi_del_locked()`).
- Stacked-device graph APIs: upper/lower queries, walks, and link management including `netdev_has_upper_dev*()`, `netdev_master_upper_dev_get*()`, lower iterators, `netdev_walk_all_upper_dev_rcu()`, `netdev_walk_all_lower_dev*()`, `netdev_upper_dev_link()`, `netdev_master_upper_dev_link()`, `netdev_upper_dev_unlink()`, adjacency change prepare/commit/abort, bonding/lower-state notifications.
- User-visible device attributes and port helpers: promiscuity/allmulti/flags, `netif_get_flags()`, `netif_change_flags()`, MTU setters, TX queue length, group, MAC address notification/get/set, carrier change, physical port ID/name/parent ID, port-parent comparison, proto-down state and reason.
- XDP state opening: `generic_xdp_tx()`, `do_xdp_generic()`, `generic_xdp_install()`, `dev_xdp_mode()`, `dev_xdp_bpf_op()`, `dev_xdp_prog_count()`, and the declaration/start of `dev_xdp_sb_prog_count()` at the chunk boundary.

## Control Flow

Device registration data structures are maintained through `list_netdevice()` and `unlist_netdevice()`: a device is inserted into the per-net `dev_base_head`, name hash, index hash, alt-name hashes, and xarray `dev_by_index`; removal erases the xarray entry and unlinks the same RCU lists. These helpers increment `net->dev_base_seq` for lockless list-change detection.

Name changes flow through `netif_change_name()`: validate/allocate the target name under `netdev_rename_lock`, update `dev->name`, call `device_rename()`, refresh adjacency sysfs links, delete/reinsert the primary name node around `synchronize_net()`, and notify `NETDEV_CHANGENAME`. On notifier error it rolls back once by swapping old/new names and reissuing the rename path.

Opening a device goes through `netif_open()` into `__dev_open()`: check physical presence and runtime-resume parent if needed, disable netpoll polling, emit `NETDEV_PRE_UP`, set `__LINK_STATE_START`, validate address, call `ndo_open`, re-enable netpoll, then mark link up, set RX mode, activate qdiscs, and add device-address randomness. Closing batches through `netif_close_many()` and `__dev_close_many()`: emit `NETDEV_GOING_DOWN`, clear running state with a memory barrier, deactivate qdiscs, call `ndo_stop`, clear up state, re-enable netpoll, then emit `NETDEV_DOWN`.

Notifier registration uses both a global `netdev_chain` and per-net `net->netdev_chain`. New notifiers are replayed against already registered devices unless `dev_boot_phase` is active. Global registration takes `pernet_ops_rwsem` plus RTNL to avoid setup/cleanup races; per-net and dev-net variants lock the relevant net namespace and support device namespace movement via `move_netdevice_notifiers_dev_net()`.

The TX path in `__dev_queue_xmit()` resets MAC header, handles scheduler TX timestamps, initializes qdisc packet length/segment accounting, enters RCU-BH, runs cgroup priority and optional egress netfilter/TCX classifiers, drops or forces dst based on device flags, selects a TX queue through device `ndo_select_queue`, XPS, socket cache, or skb hash, and either enqueues to qdisc or directly calls the driver's `ndo_start_xmit` under the TX queue lock. Validation before hard xmit handles unreadable frags/devmem checks, VLAN push-in, socket-level validation, GSO segmentation, software checksum fallback, linearization, and xfrm validation.

The RX enqueue path `netif_rx_internal()` optionally picks a target CPU with RPS/RFS and then calls `enqueue_to_backlog()`. That helper rejects non-running devices, applies backlog and flow-limit drops, schedules backlog NAPI when the queue transitions from empty, appends the skb to `softnet_data.input_pkt_queue`, and saves queue-tail state for RFS ordering.

The receive processing path `netif_receive_skb_internal()` handles timestamp deferral, optional RPS redirect back to backlog, and then calls `__netif_receive_skb()`. The core receive loop resets headers, optionally runs generic XDP, strips VLAN tags, delivers taps, runs ingress TC/netfilter, invokes RX handlers, performs VLAN device lookup and `RX_HANDLER_ANOTHER` recursion, then dispatches to matching packet-type handlers with delayed delivery of the previous handler to minimize skb clones. List receive preserves ordering by grouping packets by final packet type and original device.

NAPI scheduling is split between softirq polling and threaded polling. `____napi_schedule()` either wakes a NAPI kthread when threaded state is active or appends the instance to the local `softnet_data.poll_list` and raises `NET_RX_SOFTIRQ`. `net_rx_action()` drains poll lists under budget/time limits, repolls exhausted NAPI instances, sends pending RPS IPIs, and clears `in_net_rx_action` only after checking for races with new scheduling.

Stacked-device linking runs through `__netdev_upper_dev_link()`: reject self-links, cycles, nesting overflow, duplicate upper links, and second master devices; emit `NETDEV_PRECHANGEUPPER`; insert reciprocal adjacency entries and sysfs links; emit `NETDEV_CHANGEUPPER`; update upper/lower depth metadata recursively. Unlinking performs the inverse and also updates depths. Prepare/commit/abort helpers temporarily mark existing adjacencies ignored while replacing lower devices.

Flag and MTU changes are two-phase where possible: `__dev_change_flags()` mutates allowed user-controlled bits, applies multicast mode, opens/closes on `IFF_UP`, synchronizes promiscuity/allmulti counters against global flags, and then `__dev_notify_flags()` emits rtnetlink and notifier events. `netif_set_mtu_ext()` validates bounds, emits `NETDEV_PRECHANGEMTU`, calls `ndo_change_mtu` or writes `dev->mtu`, emits `NETDEV_CHANGEMTU`, and rolls back on notifier failure.

## State and Synchronization

Important global/per-CPU state in this chunk:

- `ptype_lock`, `ptype_base[]`, per-net and per-device packet-type lists for protocol/tap dispatch.
- `napi_hash_lock`, `napi_hash`, and `napi_gen_id` for NAPI ID lookup and busy-poll support.
- `softnet_data` per CPU: backlog queues, process queues, poll lists, completion queues, qdisc output queues, RPS IPI lists, drop counters, and softirq bookkeeping.
- `system_page_pool` per CPU for generic XDP skb copy-on-write/data preparation.
- Static keys for backlog threads, ingress/egress queues, TC software action, timestamping, XPS, RPS/RFS, generic XDP, and TCX.
- Device-level state: `dev->flags`, `gflags`, `state` bits, queue counts, traffic-class maps, XPS maps, NAPI list/configs, `rx_handler`, adjacency lists, offload xstats pointer, XDP state array, proto-down fields, name nodes, and aliases.

Locking is highly context-specific: RTNL and per-net RTNL protect device list and notifier topology changes; RCU protects read-side lookup of devices, packet types, NAPI hash entries, rx handlers, and adjacency lists; per-device `netdev_lock`/ops-compat locks protect device instance state; per-queue spinlocks protect TX; qdisc locks or lockless qdisc seqlock/defer lists serialize qdisc enqueue/run; backlog helpers choose local IRQ disabling or `input_pkt_queue.lock` depending on PREEMPT_RT, RPS, and backlog-thread mode. Several APIs explicitly require RTNL, RCU, softirq, IRQ-off, or netdev locks.

Reference management uses `dev_hold()`/`dev_put()`, newer tracker-based `netdev_hold()`/`netdev_put()`, RCU callbacks for name and adjacency nodes, `bpf_prog_inc()`/`bpf_prog_put()` for XDP programs, and kthread lifecycle management for threaded NAPI.

## Dependencies and Integration Points

This chunk depends heavily on public networking headers and subsystems: `linux/netdevice.h`, `skbuff.h`, rtnetlink, qdisc/sch_generic, TC actions/classifiers, netfilter ingress/egress, XDP/BPF, XFRM, VLAN/MPLS/GSO/checksum helpers, page_pool/devmem support, RPS/RFS CPU maps, sysfs device model, devlink compatibility, audit, runtime PM, netpoll, tracepoints, and per-net namespace infrastructure.

Driver integration is primarily through `netdev_ops`: `ndo_open`, `ndo_stop`, `ndo_validate_addr`, `ndo_fill_metadata_dst`, `ndo_fill_forward_path`, `ndo_select_queue`, `ndo_features_check`, `ndo_start_xmit` via `netdev_start_xmit()`, `ndo_rx_flow_steer`, `ndo_bpf`, `ndo_change_rx_flags`, `ndo_change_mtu`, `ndo_set_mac_address`, `ndo_change_carrier`, `ndo_get_phys_port_id`, `ndo_get_phys_port_name`, `ndo_get_port_parent_id`, and `ndo_sk_get_lower_dev`.

User-space visibility comes through rtnetlink messages (`rtmsg_ifinfo()`), sysfs adjacency links, netdev notifier events, ethtool-related data-split checks in the XDP opening, audit records for promiscuous mode, and netlink extack messages for validation failures.

## Risks and Edge Cases

- Many helpers return raw device pointers without references and rely on RTNL or RCU. Misusing `__dev_get_*()` or RCU lookup results can race unregister/free paths.
- The rename path has a rollback loop involving `device_rename()`, notifier failure, adjacency sysfs link renaming, and RCU name-node replacement; partial rollback failure is logged but cannot fully restore all observers.
- Packet type handlers can mutate skbs; list ordering and delayed `pt_prev` delivery are deliberately arranged to avoid clone/copy-on-write corruption. Changing packet-type list ordering is high risk.
- TX validation has multiple drop paths that consume skb ownership. Callers of `__dev_queue_xmit()` cannot retry without holding a separate reference.
- Locking differs under PREEMPT_RT and backlog-thread mode. Backlog queue code uses different IRQ/spinlock combinations, so assumptions valid in non-RT softirq mode may be wrong on RT kernels.
- RPS/RFS preserves flow ordering with queue-tail snapshots and CPU liveness checks; changes to `rps_input_queue_head/tail` accounting can reorder flows or leak hardware flow filters.
- Generic XDP has semantic differences from native XDP: it bypasses qdisc/taps on XDP_TX, mutates skb head/tail/frags after BPF helpers, disables LRO/GRO_HW on install, and can starve qdisc traffic.
- NAPI state bits are a dense state machine. Races among threaded mode, busy poll, disable/enable, watchdog timers, and netpoll locks are controlled by atomic cmpxchg loops, barriers, and delayed kthread stop; small changes can deadlock, lose interrupts, or double-poll a NAPI.
- Adjacency graphs enforce no cycles and `MAX_NEST_DEV`; ignore flags during prepare/abort are subtle and required for replace operations. Sysfs link failures trigger rollback only at insertion time.
- Promiscuity and allmulti counters can overflow/wrap if misbalanced. The code treats zero after positive increment as overflow and logs warnings, but callers must pair increments/decrements correctly.
- MTU and TX queue length changes rely on notifier rollback. A notifier error after device mutation can require manual rollback, and not all downstream subsystems may be perfectly reversible.
- `netdev_offload_xstats_disable_all()` calls disable for L3 without checking enabled state in this chunk; callers must avoid using it on devices without enabled offload xstats or accept `-EALREADY` from the inner API if changed.

## Unresolved Cross-Chunk References

- The source file continues after line 10246. `dev_xdp_sb_prog_count()` starts at line 10246 but its body, export, and all later XDP attach/link/update logic are outside this chunk.
- XDP helpers referenced here but completed later include `dev_xdp_install()`, `dev_xdp_uninstall()`, `dev_xdp_attach()`, BPF link operations, `bpf_xdp_link_attach()`, and `dev_change_xdp_fd()`.
- Device registration/unregistration, allocation/freeing, feature reconciliation, stats, namespace movement, per-net initialization, default device cleanup, CPU hotplug, and `net_dev_init()` are declared or referenced in this chunk but implemented after the chunk boundary.
- Several callees are external to this file or outside this chunk: qdisc activation/deactivation/change helpers, `dev_set_rx_mode()`, `dev_activate()`, `dev_deactivate_many()`, `netdev_queue_update_kobjects()`, `net_rx_queue_update_kobjects()`, shaper helpers, TCX entry management, netfilter hook internals, BPF redirect internals, GRO internals, and devlink compatibility helpers.
- `dev_boot_phase` is checked here by notifier registration but its transition to post-boot occurs later in the file.
- `flush_backlogs_fallback` is declared here and allocated/initialized later.
- `net_unlink_list` and nested lockdep bookkeeping are populated here; later unregister/todo processing determines when pending nested-level synchronization is consumed.


### chunk_572c6a263cf8_0002 lines 10247-13317

# Chunk Research: chunk_572c6a263cf8_0002

Source path: `sources/linux/net/core/dev.c`
Line range: 10247-13317

## Scope

This chunk is the final third of `net/core/dev.c`. It begins inside the body of `dev_xdp_sb_prog_count()` and then covers XDP program/link attachment and teardown, ifindex reservation, netdevice feature reconciliation, queue and per-CPU stats allocation, netdevice registration and delayed unregister completion, statistics collection, netdevice allocation/freeing, unregister teardown, namespace migration, CPU hotplug cleanup, upper-device feature aggregation, per-network-namespace initialization/exit, netdevice printk wrappers, default namespace cleanup, cacheline layout assertions, per-CPU page-pool and backlog-thread setup, and the `subsys_initcall(net_dev_init)` boot initializer.

The code is core networking infrastructure. Most public entry points in this chunk require RTNL, per-net RTNL, or netdev ops locking and are exported for drivers, BPF/XDP, rtnetlink, stacking devices, and statistics users.

## APIs And Data Defined

XDP and BPF-link APIs:

- `dev_xdp_sb_prog_count(struct net_device *dev)` completes a function declared just before the chunk. It counts attached XDP programs that do not support fragments by walking `dev->xdp_state[]`.
- `netif_xdp_propagate(struct net_device *dev, struct netdev_bpf *bpf)` validates whether an XDP setup can be propagated to a lower device and calls `dev->netdev_ops->ndo_bpf`.
- `dev_xdp_prog_id(struct net_device *dev, enum bpf_xdp_mode mode)` returns the attached XDP program id for a mode, or `0`.
- `dev_xdp_set_link()` and `dev_xdp_set_prog()` store either a `struct bpf_xdp_link *` or raw `struct bpf_prog *` in one `dev->xdp_state[mode]` slot, clearing the other representation.
- `dev_xdp_install()` builds a `struct netdev_bpf`, validates HDS/memory-provider constraints, bumps `prog` refcount for driver ownership semantics, invokes the selected `bpf_op_t`, and updates generic/native XDP program accounting through `bpf_prog_change_xdp()` for non-HW modes.
- `dev_xdp_uninstall()` removes all installed XDP programs/links during netdevice teardown.
- `dev_xdp_attach()`, `dev_xdp_attach_link()`, and `dev_xdp_detach_link()` implement validation, driver install, and local state changes for raw XDP program or BPF-link attachment.
- `bpf_xdp_link_release()`, `bpf_xdp_link_detach()`, `bpf_xdp_link_dealloc()`, `bpf_xdp_link_show_fdinfo()`, `bpf_xdp_link_fill_link_info()`, and `bpf_xdp_link_update()` implement the XDP `struct bpf_link_ops`.
- `bpf_xdp_link_lops` is the `BPF_LINK_TYPE_XDP` operation table.
- `bpf_xdp_link_attach(const union bpf_attr *attr, struct bpf_prog *prog)` creates, primes, attaches, and settles an XDP BPF link.
- `dev_change_xdp_fd(struct net_device *dev, struct netlink_ext_ack *extack, int fd, int expected_fd, u32 flags)` is the fd-based attach/detach/replace path for XDP programs.
- `dev_get_min_mp_channel_count(const struct net_device *dev)` reports the highest RX channel index using a memory provider, plus one.

Registration, lifetime, and feature APIs:

- `dev_index_reserve()` and `dev_index_release()` reserve/release ifindexes in `net->dev_by_index` using xarray allocation or insertion.
- `from_cleanup_net()` detects whether current execution is the network namespace cleanup task.
- `net_todo_list`, `netdev_unregistering_wq`, and `dev_unreg_count` are delayed-unregister globals.
- `net_set_todo()` appends a device to the delayed unregister todo list.
- `netdev_sync_upper_features()` and `netdev_sync_lower_features()` reconcile `NETIF_F_UPPER_DISABLES` feature bits between stacked devices.
- `netdev_has_ip_or_hw_csum()` and `netdev_fix_features()` enforce core feature dependencies, especially checksum, TSO/GSO, GRO/LRO, RX-FCS, TLS, and UDP L4 segmentation constraints.
- `__netdev_update_features()`, `netdev_update_features()`, and `netdev_change_features()` recompute features, call driver `ndo_fix_features` and `ndo_set_features`, synchronize stacked devices, and update tunnel/VLAN filter state.
- `netif_stacked_transfer_operstate()` mirrors dormant/testing/carrier state from a lower/root device to a stacked device.
- `netif_alloc_rx_queues()`, `netif_free_rx_queues()`, `netdev_init_one_queue()`, `netif_free_tx_queues()`, and `netif_alloc_netdev_queues()` allocate and initialize RX/TX queue structures and XDP RX queue metadata.
- `netif_tx_stop_all_queues()` stops every TX subqueue.
- `netdev_do_alloc_pcpu_stats()` and `netdev_do_free_pcpu_stats()` allocate/free per-CPU stats based on `dev->pcpu_stat_type`.
- `netdev_free_phy_link_topology()` tears down PHY topology storage when PHYLIB is enabled.
- `register_netdevice()` registers a prepared netdevice under RTNL and publishes it through kobject/sysfs, device lists, notifier chains, and rtnetlink.
- `init_dummy_netdev()` initializes an unregistered dummy netdevice core.
- `register_netdev()` wraps `register_netdevice()` with per-net RTNL locking.
- `netdev_refcnt_read()` reads either per-CPU or refcount-based netdevice references.
- `netdev_unregister_timeout_secs`, `WAIT_REFS_MIN_MSECS`, and `WAIT_REFS_MAX_MSECS` control unregister wait diagnostics/backoff.
- `netdev_wait_allrefs_any()` waits until any device on a todo list reaches only its self-reference.
- `netdev_run_todo()` is invoked from `rtnl_unlock()` and completes deferred unregister cleanup after RTNL is dropped.

Statistics and allocation APIs:

- `dev_fetch_dstats()`, `dev_get_dstats64()`, `netdev_stats_to_stats64()`, `netdev_core_stats_alloc()`, `netdev_core_stats_inc()`, `dev_get_stats()`, `dev_fetch_sw_netstats()`, and `dev_get_tstats64()` provide stats conversion, per-CPU aggregation, lazy core stats allocation, and exported stats helpers.
- `dev_ingress_queue_create()` lazily creates an ingress queue when `CONFIG_NET_CLS_ACT` is enabled.
- `default_ethtool_ops` is forward-declared for default assignment.
- `netdev_set_default_ethtool_ops()` replaces the default ethtool ops table only if the device still points at the default table.
- `netdev_sw_irq_coalesce_default_on()` installs conservative software IRQ coalescing defaults before registration.
- `alloc_netdev_mqs()` allocates and initializes a `struct net_device` with private storage, refcount tracking, address lists, queue arrays, ethtool/cfg state, NAPI config, defaults, and netfilter hooks.
- `netdev_napi_exit()` removes registered NAPI structures and frees NAPI config.
- `free_netdev()` releases netdevice-owned memory or defers freeing if unregister teardown is still in progress.
- `alloc_netdev_dummy()` allocates a dummy netdevice through `alloc_netdev()`.
- `synchronize_net()` chooses normal or expedited RCU synchronization depending on cleanup-net and RTNL context.

Unregister, namespace, and boot/init APIs:

- `netdev_rss_contexts_free()` removes ethtool RSS contexts under `dev->ethtool->rss_lock`.
- `unregister_netdevice_queue()`, `unregister_netdevice_queued()`, `unregister_netdevice_many_notify()`, `unregister_netdevice_many()`, and `unregister_netdev()` implement single/batched unregister entry points and teardown sequencing.
- `dev_memory_provider_uninstall()` uninstalls memory-provider state from all real RX queues.
- `netif_close_many_and_unlock()` and `netif_close_many_and_unlock_cond()` close batches of devices while managing netdev locks and lockdep depth.
- `__dev_change_net_namespace()` moves a registered device between network namespaces while preserving `NETREG_REGISTERED`, changing ifindex/name/owner/kobject namespace state, and emitting unregister/register notifications.
- `dev_cpu_dead()` drains an offline CPU's softnet queues, completion queues, output queues, poll list, RPS IPIs, and backlog input queues.
- `netdev_increment_features()` and `netdev_compute_master_upper_features()` aggregate lower-device feature sets into a master/upper device.
- `netdev_create_hash()`, `netdev_init()`, `netdev_exit()`, and `netdev_net_ops` manage per-network-namespace device name/index hashes and notifier chain initialization.
- `netdev_drivername()`, `__netdev_printk()`, `netdev_printk()`, and the `define_netdev_printk_level()` expansions implement driver/device-aware netdevice logging helpers.
- `default_device_exit_net()`, `default_device_exit_batch()`, and `default_device_ops` handle net namespace exit by migrating eligible devices to `init_net` and unregistering the remaining devices in reverse registration order.
- `net_dev_struct_check()` asserts cacheline group layout constraints for hot `struct net_device` fields.
- `SYSTEM_PERCPU_PAGE_POOL_SIZE`, `net_page_pool_create()`, backlog NAPI thread helpers, `backlog_threads`, `net_dev_init()`, and `subsys_initcall(net_dev_init)` initialize the network device core at boot.

## Control Flow

XDP install and link attachment:

1. `netif_xdp_propagate()` rejects devices without `ndo_bpf`, rejects attaching non-frag-capable XDP to TCP data split, rejects propagation while any RX queue has a memory provider, then delegates to the driver `ndo_bpf`.
2. `dev_xdp_install()` must run with netdev ops locked. It repeats HDS/memory-provider guards, fills `struct netdev_bpf`, increments `prog` before calling the driver BPF op, drops that increment if the driver rejects the install, and updates non-HW XDP program accounting after a successful driver op.
3. `dev_xdp_attach()` validates mutually exclusive raw program versus BPF-link attach, XDP mode flags, replace semantics, ambiguity when several modes are active, active-link conflicts, upper-device XDP conflicts, expected old-program match, generic/native mutual exclusion, offload mode compatibility, device-bound program compatibility, and forbidden `BPF_XDP_DEVMAP`/`BPF_XDP_CPUMAP` attach types.
4. If the effective program changes, `dev_xdp_attach()` obtains the mode-specific BPF op from pre-chunk `dev_xdp_bpf_op()` and calls `dev_xdp_install()`. Only after driver success does it store the link/prog in `dev->xdp_state[]` and put the previous program.
5. BPF-link release and detach acquire RTNL and ops lock, detach if `xdp_link->dev` is still present, and then clear the link's device pointer. This handles races with netdevice teardown, where `dev_xdp_uninstall()` may already have set `link->dev = NULL`.
6. BPF-link update validates the link still has a device, optional old program matches, type and expected attach type are unchanged, and no-op updates avoid touching the driver. Real updates install the new program under ops lock, then atomically exchange `link->prog` and put the old program.
7. `bpf_xdp_link_attach()` gets the target device by ifindex in the current network namespace, allocates a `struct bpf_xdp_link`, primes a BPF fd, attaches through `dev_xdp_attach_link()`, and either settles the fd or cleans up the primer and drops the device ref.
8. `dev_change_xdp_fd()` converts new and expected fds to XDP programs with device permission depending on mode, delegates all validation to `dev_xdp_attach()`, and releases references on error or after old-program comparison.

Feature update flow:

1. `__netdev_update_features()` starts from `netdev_get_wanted_features()`.
2. Driver `ndo_fix_features`, if present, can adjust the requested mask.
3. Core `netdev_fix_features()` enforces hard dependencies and exclusions.
4. Upper devices can force some bits off through `netdev_sync_upper_features()`.
5. If features differ, driver `ndo_set_features` is called if available; negative errors are logged and reported as a forced notification condition.
6. Lower devices are synchronized through `netdev_sync_lower_features()`, which can lock each lower device, clear wanted bits, update features, and emit feature-change notifications.
7. RX UDP tunnel port and VLAN filter changes have special ordering: `dev->features` is set before get-info operations and after drop-info operations so helper callbacks see the expected enabled state.
8. `netdev_update_features()` emits `netdev_features_change()` only when `__netdev_update_features()` reports a change; `netdev_change_features()` emits unconditionally after recomputation.

Registration flow:

1. `register_netdevice()` validates boot phase, RTNL, net namespace, ethtool ops, name, and allocates the primary name node.
2. Driver `ndo_init()` is called before feature finalization. Positive driver returns are normalized to `-EIO`.
3. The function validates VLAN acceleration callbacks, warns about ops-locked RX mode requirements, allocates per-CPU stats, reserves an ifindex, folds software feature defaults into `hw_features` and `features`, and initializes `wanted_features`.
4. It augments inheritable features for TSO mangle-id, VLAN highdma, tunnel SG/GSO partial, and MPLS SG.
5. It sends `NETDEV_POST_INIT`, registers the kobject, sets `reg_state` to registered, updates features under ops lock, marks the device present, initializes linkwatch and scheduler state, takes the registration hold, lists the device, stores permanent address, and notifies `NETDEV_REGISTER`.
6. On notifier failure after list insertion, it disables automatic free, queues unregister, and exits. Earlier failures unwind through `NETDEV_PRE_UNINIT`, ifindex release, per-CPU stats free, driver uninit, private destructor, and name-node free.
7. `register_netdev()` is the lock-taking wrapper using `rtnl_net_lock_killable()` and `rtnl_net_unlock()`.

Delayed unregister flow:

1. `unregister_netdevice_queue()` either moves a device onto a caller-provided batch list or builds a single-device list and calls `unregister_netdevice_many()`.
2. `unregister_netdevice_many_notify()` rejects unregistered devices from the batch, marks registered devices dismantling, closes running devices in ops-locked and non-ops-locked batches, unlists each device, marks `NETREG_UNREGISTERING`, flushes all backlogs, and synchronizes packet processing.
3. For each device it shuts down qdisc and TC/XDP/memory-provider state under ops lock, unregisters BPF dev-bound state, disables offload xstats, sends `NETDEV_UNREGISTER`, optionally builds an `RTM_DELLINK` skb, flushes UC/MC addresses, altnames, RSS contexts, sends `NETDEV_PRE_UNINIT`, calls driver `ndo_uninit`, destroys the RSS mutex, flushes shapers, sends rtnetlink, asserts no upper/lower adjacency remains, unregisters kobject state, and clears XPS queues.
4. After another `synchronize_net()`, it drops the registration hold, queues each device on `net_todo_list`, increments `dev_unreg_count`, and deletes the batch head.
5. `netdev_run_todo()` snapshots `net_todo_list`, drops RTNL, waits for RCU callbacks, marks devices `NETREG_UNREGISTERED`, syncs linkwatch, then repeatedly waits for any device whose refcount has reached one. For each completed device it asserts no packet-type/IP pointers remain, frees per-CPU stats, calls `priv_destructor`, optionally `free_netdev()`, and drops the kobject. When the batch count drains `dev_unreg_count`, it wakes `netdev_unregistering_wq`.
6. `netdev_wait_allrefs_any()` periodically rebroadcasts `NETDEV_UNREGISTER`, runs pending linkwatch work, waits with exponential backoff, and emits emergency diagnostics and ref tracker output when the timeout elapses.

Allocation/free flow:

1. `alloc_netdev_mqs()` validates nonzero TX/RX queue counts, allocates a flexible `struct net_device`, initializes refcount tracking, address state, namespace, GSO/GRO/TSO defaults, list heads, locks, private flags, and runs the caller setup callback.
2. It assigns queue counts, allocates TX queues, allocates RX queues and XDP RX metadata, allocates ethtool and config objects, points `cfg_pending` at `cfg`, allocates NAPI config sized to max(TX,RX), copies name and defaults, initializes netfilter netdev hooks, and returns the device.
3. Any allocation failure after queues/config are partially initialized calls `free_netdev()` while the device is still uninitialized, causing immediate direct memory cleanup rather than device-core release.
4. `free_netdev()` handles deferred free while unregistering, frees config/ethtool/queues/ingress/address/NAPI/cpu-rmap/ref-tracker/per-CPU/core/XDP/PHY/mutex state, directly `kvfree()`s uninitialized or dummy devices, and otherwise transitions `NETREG_UNREGISTERED` to `NETREG_RELEASED` before `put_device()`.

Namespace move flow:

1. `__dev_change_net_namespace()` rejects immutable, unregistered, or same-net moves.
2. It validates destination primary name or prepares a pattern-derived name, rejects alternate-name conflicts, and reserves either a requested ifindex or a conflict-free generated ifindex in the target namespace.
3. It locks ops, closes the device, unlists it, marks `moving_ns`, synchronizes packet processing, shuts down qdisc, emits `NETDEV_UNREGISTER` while keeping `reg_state` as registered, emits old-namespace rtnetlink/kobject removal, deletes adjacent links, moves per-net device notifiers, switches `dev_net` and ifindex, optionally renames, updates kobject name, emits add uevent, recreates adjacent links, changes owner, clears `moving_ns`, lists the device in the target namespace, emits `NETDEV_REGISTER`, sends `RTM_NEWLINK`, and synchronizes again.

Boot and namespace exit flow:

1. `net_dev_init()` runs as a subsystem initcall during boot while `dev_boot_phase` is still set. It checks `struct net_device` cacheline layout, initializes proc and kobject support, packet type hash lists, pernet netdev state, flush-backlog fallback, per-CPU softnet data, per-CPU page pools, deferred skb nodes, optional backlog NAPI threads, loopback pernet devices, default-device namespace exit ops, TX/RX softirqs, CPU hotplug dead callback, and timestamp static key state for housekeeping CPUs.
2. If initialization fails while `rc < 0`, it unregisters/destroys any per-CPU system page pools already created.
3. `default_device_exit_batch()` runs under RTNL during namespace teardown, first pushes eligible physical/refundable devices back to `init_net`, then deletes or unregisters remaining devices in reverse registration order, and finally unregisters the batch.

## State And Data Effects

The chunk mutates several central `struct net_device` fields:

- XDP state: `dev->xdp_state[mode].prog`, `dev->xdp_state[mode].link`, and BPF-link `link->prog`/`link->dev`.
- Feature state: `features`, `wanted_features`, `hw_features`, `vlan_features`, `hw_enc_features`, `mpls_features`, `gso_partial_features`, `mangleid_features`, TSO limits, and offload filter/tunnel state.
- Registration/lifetime state: `reg_state`, `dismantle`, `needs_free_netdev`, `moving_ns`, `ifindex`, `name`, `name_node`, namespace membership, kobject state, device lists, notifier lists, and registration hold tracking.
- Queue state: `_tx`, `_rx`, `real_num_*_queues`, XDP RX queue metadata, qdisc state, ingress queue, XPS maps, memory-provider parameters, and close/unregister list nodes.
- Statistics state: `lstats`, `tstats`, `dstats`, `core_stats`, `stats`, and per-CPU counters.
- Address and namespace state: unicast/multicast address lists, alternate names, adjacent links, user namespace ownership, and per-net notifier registrations.

Global/per-net/per-CPU state touched by this chunk includes:

- `net_todo_list`, `netdev_unregistering_wq`, and `dev_unreg_count`.
- `net->dev_base_head`, `net->dev_name_head`, `net->dev_index_head`, `net->dev_by_index`, and `net->netdev_chain`.
- `ptype_base[]`, per-CPU `softnet_data`, `system_page_pool.pool`, `net_hotdata.skb_defer_nodes`, and optional `backlog_napi` threads.
- Softirq registration for `NET_TX_SOFTIRQ` and `NET_RX_SOFTIRQ`, and CPU hotplug state `CPUHP_NET_DEV_DEAD`.

Synchronization is central. RTNL is asserted for registration, unregister, XDP attach, and namespace moves. Netdev ops locking is asserted or acquired around driver operations, XDP install/uninstall, feature updates, qdisc shutdown, and selected close paths. RCU barriers and `synchronize_net()` separate unlisting/teardown from readers and packet paths. Per-CPU stat readers use `u64_stats_fetch_begin/retry`; lazy `core_stats` allocation uses `cmpxchg()` plus `READ_ONCE()` pairing.

## Dependencies

Internal helpers and definitions from earlier in `dev.c`:

- XDP helpers immediately before the chunk: `struct bpf_xdp_link`, `dev_xdp_mode()`, `dev_xdp_bpf_op()`, `dev_xdp_link()`, `dev_xdp_prog()`, and `dev_xdp_prog_count()`.
- Device list/name/index helpers: `list_netdevice()`, `unlist_netdevice()`, `dev_get_valid_name()`, `dev_prep_valid_name()`, `netdev_name_in_use()`, name-node allocation/free/altname helpers, `netdev_adjacent_*()`, and adjacency walk helpers.
- Lock helpers: `netdev_lock()`, `netdev_unlock()`, `netdev_lock_ops()`, `netdev_unlock_ops()`, `rtnl_net_lock_killable()`, `rtnl_net_unlock()`, `rtnl_net_dev_lock()`, and `rtnl_net_dev_unlock()`.
- Notifier helpers: `call_netdevice_notifiers()`, `call_netdevice_notifiers_info()`, and per-device/per-net notifier move helpers.
- Queue/NAPI/packet helpers: `netif_close_many()`, `netif_close()`, `dev_shutdown()`, `dev_tcx_uninstall()`, `flush_all_backlogs()`, `process_backlog()`, `____napi_schedule()`, `netif_rx()`, `napi_threaded_poll_loop()`, and softirq handlers `net_tx_action()`/`net_rx_action()`.

Kernel subsystem dependencies:

- BPF/XDP: `struct bpf_prog`, `struct bpf_link`, `struct netdev_bpf`, `bpf_link_init/prime/settle/cleanup`, `bpf_prog_get_type_dev`, `bpf_prog_put/inc`, `bpf_prog_change_xdp`, `bpf_prog_is_offloaded`, `bpf_prog_is_dev_bound`, `bpf_offload_dev_match`, `bpf_dev_bound_netdev_unregister`, XDP modes and flags.
- Netdevice driver API: `struct net_device`, `struct net_device_ops`, `ndo_bpf`, `ndo_init`, `ndo_uninit`, `ndo_fix_features`, `ndo_set_features`, VLAN callbacks, stats callbacks, RX mode callbacks, `struct ethtool_ops`.
- Rtnetlink/kobject/device core: `rtmsg_ifinfo*()`, `netdev_register_kobject()`, `netdev_unregister_kobject()`, `device_rename()`, `kobject_uevent()`, `put_device()`, `dev_set_uevent_suppress()`.
- Namespace/pernet: `struct net`, `register_pernet_subsys()`, `register_pernet_device()`, `peernet2id_alloc()`, `dev_net_set()`, `cleanup_net_task`, `init_net`, loopback and default device pernet ops.
- Memory and concurrency: xarray APIs, percpu allocation/free, refcount/percpu-ref helpers, ref tracker, mutex/spinlock/list APIs, RCU, wait queues, atomic counters, CPU hotplug, SMP boot threads, softirqs.
- Feature/offload subsystems: VLAN filter helpers, UDP tunnel NIC helpers, offload xstats, XPS, TCX, net shaper, page pool, XDP page-pool registration, GRO, RPS/RFS.

## Risks And Invariants

- XDP program lifetime depends on asymmetric ownership rules: drivers assume a passed program has an extra reference and drop it on detach/replace, while `dev->xdp_state` or `bpf_link` also owns a reference. `dev_xdp_install()` increments before driver install and error-unwinds that increment.
- `dev_xdp_uninstall()` skips modes with no BPF op even if local state has a program; callers must ensure unsupported states cannot be left installed. A failed detach during teardown is only `WARN_ON`.
- BPF links deliberately do not hold a netdevice reference. Correctness relies on RTNL and teardown setting `xdp_link->dev = NULL` before the netdevice can disappear.
- `dev_xdp_attach()` checks upper-device XDP programs without visibly taking an RCU read lock in this chunk; callers rely on RTNL/adjacency locking rules established elsewhere.
- Memory-provider and TCP data split checks block non-frag-capable XDP install/propagation. Any future XDP path that bypasses `dev_xdp_install()` or `netif_xdp_propagate()` could violate those constraints.
- Feature update ordering for UDP tunnel and VLAN filters is subtle because helpers inspect `dev->features`; moving `dev->features = features` across get/drop operations can break offload synchronization.
- `__netdev_update_features()` can return `-1` for a driver failure but public wrappers treat any nonzero as a notification trigger. Callers should not assume the return value is a conventional errno.
- `register_netdevice()` has multiple unwind phases. After `NETDEV_REGISTER` failure, it queues unregister and expects explicit `free_netdev()` behavior adjustments through `needs_free_netdev = false`.
- Unregister completion can stall indefinitely on leaked references. The code mitigates with rebroadcast unregister notifications, RCU barriers, linkwatch draining, backoff, and periodic emergency diagnostics.
- Batched unregister holds and releases different lock classes depending on `netdev_need_ops_lock()` and lockdep depth. Changing close ordering risks lockdep recursion or deadlock.
- `free_netdev()` warns if `dev->cfg != dev->cfg_pending`; pending config replacement code outside this chunk must restore that invariant before final free.
- Namespace movement intentionally leaves `reg_state` as `NETREG_REGISTERED` while sending unregister/register notifications so stacked protocols can distinguish a move from destruction. Code that keys only on notifiers can mis-handle moves if it ignores `moving_ns`.
- `dev_cpu_dead()` manipulates per-CPU softnet queues with IRQs disabled for queue migration, then re-enqueues backlog packets via `netif_rx()`. Any changes here affect CPU hotplug packet preservation and RPS accounting.
- Boot initialization has partial cleanup only for system page pools when `rc < 0`; earlier initialized global/pernet state may rely on initcall failure semantics and broader kernel boot handling.

## Unresolved Cross-Chunk References

- The chunk starts mid-function at line 10247. The signature of `dev_xdp_sb_prog_count()` and the XDP helper definitions it uses are in the previous chunk around lines 10188-10246.
- `generic_xdp_install()` is defined earlier in this file and is returned by pre-chunk `dev_xdp_bpf_op()` for generic/SKB XDP mode.
- Netdevice list, name-node, hash, adjacency, notifier, lock, and queue helpers called throughout registration/unregister/move paths are defined in earlier chunks of `dev.c`.
- `unregister_netdevice()` is used by wrappers in this chunk but its visible implementation is likely a macro or helper outside this range; this chunk shows the queue/many implementation it relies on.
- `dev_change_net_namespace()` is called by namespace exit code, while this chunk defines `__dev_change_net_namespace()`; the public wrapper and its locking/argument handling are outside this range.
- `loopback_net_ops`, `default_ethtool_ops` contents, `nf_hook_netdev_init()`, page-pool globals, `flush_backlogs_alloc()`, and softirq handlers are declared or defined outside this chunk.
- Many feature masks and struct layouts (`NETIF_F_*`, `MASTER_UPPER_DEV_*`, `struct net_device` cacheline groups, `struct softnet_data`, `struct bpf_xdp_link` fields before the chunk) are defined in headers or earlier source sections and must be consulted for a complete type-level model.

