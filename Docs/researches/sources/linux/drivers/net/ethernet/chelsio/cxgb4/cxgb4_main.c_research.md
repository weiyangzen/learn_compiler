# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cxgb4_main.c

## Purpose

`cxgb4_main.c` is the primary Linux PCI and netdev driver body for Chelsio T4/T5/T6 Ethernet adapters. It registers the PCI driver, probes and initializes adapters, configures firmware, resources, interrupts, queues, ports, netdev operations, offload integration, SR-IOV management, traffic-control hooks, tunnel offloads, error recovery, shutdown, and teardown.

The file also integrates the filter subsystem by including `cxgb4_filter.h`, enabling hash filters when firmware/hardware support is detected, dispatching filter completion CPLs from the firmware event queue, creating server filters for offload listens, and clearing filters on removal.

## Important APIs and Data Structures

- Module/PCI globals: `cxgb4_driver_name`, `cxgb4_pci_tbl`, firmware filenames, module parameters `msi`, `rx_dma_offset`, `select_queue`, `dbfifo_int_thresh`, and `dbfifo_drain_delay`.
- Driver-private global lists/locks: `adapter_list`, `uld_list`, `uld_mutex`, `cxgb4_debugfs_root`, notifier state for netevents and IPv6 address changes.
- `struct adapter`: central object allocated in `init_one()`, holding PCI device state, memory windows, firmware mailbox info, flags, `struct sge`, TID tables, resource ranges, port netdevs, offload ULD state, debugfs, HMA, and workqueue tasks.
- `struct port_info`: per-netdev private data holding adapter pointer, port IDs, VI IDs, queue-set layout, link configuration, DCB state, scheduling state, timestamping state, and mirror-VI data.
- `struct sge`: queue state used to allocate ingress, egress, firmware event, Ethernet, control, offload, mirror, and PTP queues.
- Netdev ops table `cxgb4_netdev_ops`: open/stop, transmit, queue selection, stats, RX mode, MAC address, features, ioctl, MTU, netpoll, max-rate, TC setup, features check/fix, and hardware timestamp operations.
- PCI driver `cxgb4_driver`: probe `init_one()`, remove `remove_one()`, shutdown `shutdown_one()`, optional SR-IOV configure, and EEH error handlers.
- Exported service APIs include TID allocation/free, server create/remove, queue/port helpers, MTU selection, TCP stats, EQ cache flush, TPTE read, SGE timestamp read, BAR2 queue register lookup, and doorbell recovery entry points.

## Control Flow

Module load calls `cxgb4_init_module()`, creates the debugfs root, registers the PCI driver, and registers the IPv6 address notifier when enabled. Module unload reverses those actions in `cxgb4_cleanup_module()`.

PCI probe starts in `init_one()`. It requests PCI regions, enables the device, maps BAR0, allocates and seeds `struct adapter`, waits for hardware readiness, determines chip/PF identity, handles non-owned PF functions, configures DMA, creates the workqueue, initializes locks and work items, prepares the adapter, maps BAR2 for non-T4 chips, sets memory windows, and calls `adap_init0()`.

`adap_init0()` establishes firmware contact, optionally updates firmware, loads or selects a firmware configuration file, initializes firmware, queries PF resources and capabilities, reads port vectors, initializes SGE basics, discovers queue and filter ranges, CLIP ranges, active filter ranges, offload/RDMA/iSCSI/crypto resources, hash table parameters, filter2 support, and capability flags. It calls `init_hash_filter()` when NIC hash-filter capability is present. It also reads and adjusts MTU tables and prepares hardware-specific parameters.

After firmware/resource discovery, `init_one()` allocates per-port netdevs, assigns features and netdev operations, initializes ethtool support, initializes ports, configures queue counts via `cfg_queues()`, allocates SMT/L2T/CLIP/scheduler/TID/tc/ethtool filter state, chooses MSI-X/MSI/INTx, initializes RSS, allocates non-data and firmware SGE queues, registers netdevs, sets up debugfs, enables ULDs, and starts PTP/thermal support where available.

Opening the first netdev calls `cxgb_open()`. If the adapter is not fully initialized, it calls `cxgb_up()`, which allocates SGE queues, configures RSS, requests interrupts, enables NAPI/RX, starts SGE, enables interrupts, marks full init done, notifies ULDs, and updates CLIP state. `cxgb_open()` then refreshes port info, starts link/MAC/VI setup via `link_start()`, starts mirror queues if configured, and starts Tx queues. `cxgb_close()` stops Tx/carrier, disables the port, resets DCB, and tears down mirror state.

The firmware event queue handler `fwevtq_handler()` is a key integration point. It handles egress updates, firmware messages, L2T/SMT replies, filter replies (`filter_rpl()`), hash filter active-open replies (`hash_filter_rpl()`), hash delete abort replies (`hash_del_filter_rpl()`), and SRQ replies.

Remove flows through `remove_one()`. It calls `clear_all_filters()` before marking shutdown, destroys workqueues, detaches ULDs, unregisters netdevs, frees HMA, disables interrupts, frees MPS references, debugfs, PTP, thermal, SGE, MSI-X, ULD memory, hardware tables, MAC hash entries, CLIP tables, BAR mappings, PCI device state, and the adapter object. Shutdown uses `shutdown_one()` for a lighter quiesce path.

EEH recovery uses `eeh_err_detected()`, `eeh_slot_reset()`, `eeh_resume()`, `eeh_reset_prepare()`, and `eeh_reset_done()` to detach netdevs, disable resources, reinitialize firmware/ports/queues, and reopen registered ports after PCI error recovery.

## Dependencies

- Linux kernel subsystems: PCI, netdev, NAPI/interrupts, MSI/MSI-X, debugfs, firmware loader, workqueues, notifier chains, VLAN, bonding, neighbour events, IPv6, UDP tunnel offload, XFRM, TLS, SR-IOV, thermal, and EEH.
- cxgb4 local modules: `cxgb4.h`, `cxgb4_filter.h`, register/value/message/firmware headers, DCB, SRQ, debugfs, CLIP, L2T, SMT, scheduler, tc u32/flower/mqprio/matchall, PTP, and cudbg.
- Firmware and hardware helper functions with `t4_`/`cxgb4_` prefixes perform mailbox commands, register access, queue allocation, MAC filters, VI setup, firmware init, memory reads/writes, SGE start/stop, ULD setup, and hardware table management.
- Compile-time feature flags gate large behavior areas: DCB, FCoE, PCI IOV, IPv6, TLS device offload, IPsec inline, netpoll, debugfs, thermal, and kdump behavior.

## Integration Points

- Linux PCI core enters via `cxgb4_driver`; Linux networking enters via `cxgb4_netdev_ops`.
- Firmware event processing integrates with filter, L2T, SMT, SRQ, and generic firmware reply handlers.
- ULD integration uses `adapter_list`, `uld_list`, `notify_ulds()`, `detach_ulds()`, and exported TID/server/queue helper APIs for RDMA, iSCSI, crypto, TLS, and related offloads.
- TC integration maps mqprio, flower, u32, and matchall setup callbacks to cxgb4-specific offload modules.
- UDP tunnel integration programs VXLAN/GENEVE ports and raw MAC match-all filters on supported chips.
- SR-IOV integration creates a management netdev and uses VF mailbox/parameter commands to set VF MAC, VLAN, rate, and link state.
- Filter integration includes `init_hash_filter()` during capability setup, `cxgb4_init_ethtool_filters()` after TID table setup, `clear_all_filters()` during remove, and filter reply dispatch from `fwevtq_handler()`.

## Risks

- Initialization has many staged resources with chip- and firmware-dependent branches. Error paths must free only what was allocated and must preserve firmware/PCI state correctly.
- Queue sizing depends on PF resources, CPU count, port speeds, DCB, offload counts, MSI-X availability, ETHOFLD, and mirror queues. Miscalculation can leave too few queues, invalid vector mappings, or disabled offload unexpectedly.
- Asynchronous workqueue tasks for TID release, doorbell full/drop recovery, and fatal-error notification can reference adapter state during teardown; `remove_one()` and `cxgb_down()` ordering is therefore critical.
- Firmware capability and configuration-file handling can proceed with degraded features. Callers need to check flags such as `CXGB4_FW_OK`, `params.offload`, `params.ethofld`, `params.crypto`, and `params.hash_filter`.
- Netdev operations often call firmware commands and hardware register paths. Link-down or not-full-init cases are rejected in TC and rate-limit paths, but new operations must follow the same guard pattern.
- Filter and server-filter integration crosses `cxgb4_main.c` and `cxgb4_filter.c`; index translation between STIDs, SFTIDs, FTIDs, high-priority FTIDs, and hardware TIDs is easy to break.
- Optional TLS/IPsec hooks rely on ULD registration under `uld_mutex`; missing ULD handles must return `-EOPNOTSUPP` without leaving feature refcounts inconsistent.

## Test and Build Signals

- Build signals include successful compilation across enabled feature combinations, especially with/without `CONFIG_PCI_IOV`, `CONFIG_IPV6`, `CONFIG_CHELSIO_T4_DCB`, `CONFIG_CHELSIO_TLS_DEVICE`, `CONFIG_CHELSIO_IPSEC_INLINE`, `CONFIG_DEBUG_FS`, and `CONFIG_NET_POLL_CONTROLLER`.
- Probe smoke tests should show PCI resources mapped, firmware contacted, configuration file selected, PF resources queried, queues configured, at least one netdev registered, and adapter/port info logged.
- Open/close tests should verify queue allocation, interrupt request/free, NAPI enable/disable, link start/stop, RSS programming, mirror queue start/stop, and carrier transitions.
- Filter integration tests should exercise firmware event queue dispatch to `filter_rpl()`, `hash_filter_rpl()`, and `hash_del_filter_rpl()` plus remove-time `clear_all_filters()`.
- Failure-path tests should cover firmware absence or mismatch, no configuration file, insufficient MSI-X vectors, insufficient queue resources, TID table allocation failure, L2T/SMT/CLIP allocation failure, PCI error recovery, and shutdown while operations are pending.
- Runtime offload tests should cover TC flower/u32/matchall/mqprio callbacks, UDP tunnel port add/remove, SR-IOV VF management, TLS/IPsec ULD absence/presence, server TID allocation and release, and doorbell full/drop recovery.
