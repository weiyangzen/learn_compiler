# Research: sources/linux/drivers/net/ethernet/intel/iavf/iavf_main.c

## Purpose

`iavf_main.c` is the central PCI/netdev lifecycle file for the Intel Adaptive Virtual Function driver. It owns module registration, PCI probe/remove, power management, netdev operations, interrupt setup, queue allocation, reset/recovery, PF virtchnl negotiation, RSS initialization, VLAN/MAC/cloud/FDIR filter coordination, traffic-control offloads, and feature negotiation.

Most hardware-affecting operations are asynchronous. Callbacks update adapter state and set `adapter->aq_required` flags; watchdog/adminq/reset work items then serialize communication with the PF and react to completions.

## Important APIs/Data Structures

- `iavf_driver` is the `struct pci_driver` registered by module init and wired to probe, remove, shutdown, and PM callbacks.
- `iavf_netdev_ops` defines the netdev surface: open/stop, transmit, async RX mode sync, MAC address changes, MTU changes, VLAN add/delete, feature validation, feature setting, TC setup, queue shapers, and hardware timestamp config.
- `iavf_status_to_errno()` and `virtchnl_status_to_errno()` map internal/PF status codes to Linux errno values.
- Memory wrappers `iavf_allocate_dma_mem_d()`, `iavf_free_dma_mem()`, `iavf_allocate_virt_mem()`, and `iavf_free_virt_mem()` support shared AdminQ code.
- Work items: `watchdog_task`, `adminq_task`, `reset_task`, and `finish_config` drive state transitions, AQ processing, reset, and RTNL-sensitive netdev registration/queue updates.
- Interrupt helpers allocate MSI-X vectors, map rings to q-vectors, request/free IRQs, and enable/disable misc and traffic interrupts.
- Queue/RSS helpers allocate rings, q-vectors, RSS key/LUT, descriptor resources, and configure RSS through PF AQ, direct AQ, or register writes.
- Filter lists and locks include MAC/VLAN, cloud filters, FDIR filters, and advanced RSS configs.
- TC support includes mqprio channel setup, flower cloud filters, tc u32 FDIR raw filters, and per-queue net shapers.

## Control Flow

Probe enables the PCI device, configures DMA, requests BAR regions, allocates a multiqueue netdev and adapter, maps registers, allocates QoS storage, initializes locks/lists/workqueues/waitqueues/PTP state, sets state to `__IAVF_STARTUP`, and schedules the watchdog. Full initialization continues asynchronously.

The watchdog state machine performs startup in phases: wait for reset completion, initialize AdminQ, send API version, verify PF API version, request VF resources, parse VSI/RSS sizing, negotiate extended capabilities such as VLAN V2/RXDID/PTP, process PF config, assign netdev ops/ethtool ops/features, allocate interrupts/queues/RSS, register the netdev through `finish_config`, and settle in `__IAVF_DOWN`.

Open allocates Tx/Rx descriptor resources, requests traffic IRQs, adds the primary MAC filter, restores inactive FDIR filters, configures rings and queues, moves to running, enables NAPI, schedules queue enablement, and unmasks IRQs. Close marks the VSI down, preserves only safe AQ flags, calls `iavf_down()`, waits briefly for PF queue-disable completion, and restores deferred AQ flags.

The AQ pipeline is centered on `iavf_process_aq_command()`. It checks `adapter->aq_required` in priority order and dispatches one virtchnl operation at a time for resource config, VLAN/MAC filters, queue mapping, RSS, promisc mode, ADQ channels, cloud filters, FDIR filters, advanced RSS, PTP, and stats.

The adminq task drains ARQ events with `iavf_clean_arq_element()`, dispatches them to `iavf_virtchnl_completion()`, checks AQ error bits, and re-enables misc interrupts. The watchdog schedules adminq processing once the adapter is past early init.

Reset disables misc IRQs, requests PF reset when needed, polls hardware reset state, restarts AdminQ, optionally reallocates MSI-X/ITR, reinitializes RSS, requeues config/map/vector/extended-cap requests, replays MAC/cloud filters, and if previously running reallocates descriptors, requests traffic IRQs, configures queues, re-enables queues/interrupts, and reapplies queue shapers.

Feature control maps PF capabilities to netdev features. VLAN V1/V2 offloads, RX FCS, ntuple/FDIR, ADQ, tc u32, encapsulation, USO, PTP timestamping, and RSS modes are all gated by negotiated capabilities.

Remove waits for initialization to reach a removable state, cancels work, unregisters the netdev, requests reset, releases PTP, interrupts, queues, RSS, AdminQ, BAR mappings, all filter lists, workqueue, netdev, and PCI resources.

## Dependencies

- Linux PCI, netdevice, NAPI, MSI-X, workqueue, RTNL/netdev locking, TC offload, ethtool, DMA, power management, and net shaper APIs.
- Internal iavf headers: `iavf.h`, `iavf_ptp.h`, `iavf_prototype.h`, and tracepoint definitions from `iavf_trace.h`.
- Shared AdminQ and virtchnl helpers declared in `iavf_prototype.h` and implemented outside this file.
- Tx/Rx datapath helpers such as `iavf_xmit_frame()`, `iavf_setup_tx_descriptors()`, `iavf_setup_rx_descriptors()`, `iavf_napi_poll()`, `iavf_detect_recover_hung()`, and descriptor buffer functions.
- Virtchnl send/completion helpers for all AQ operations, including filters, queues, VLAN, RSS, channels, PTP, and stats.
- FDIR APIs from `iavf_fdir.h` and ethtool setup from `iavf_ethtool.c`.

## Integration Points

- `iavf_set_ethtool_ops()` from `iavf_ethtool.c` is installed during adapter config.
- FDIR list state is shared with `iavf_fdir.c` and ethtool/tc u32 paths. Main handles link down/up restoration, feature disable, reset replay, and removal cleanup.
- RSS configuration is invoked by ethtool RSS callbacks, init, reset, and AQ processing.
- VLAN feature negotiation and netdev feature toggles translate into AQ flags consumed by the watchdog.
- TC flower offload creates cloud filters; tc u32 offload creates raw FDIR filters.
- PTP support is negotiated during extended capability init, influences Rx descriptor format selection, and is exposed through hwtstamp netdev ops.
- PF communication is mediated through AdminQ and virtchnl; state correctness depends on completion handling in other iavf files.

## Risks

- The driver has multiple asynchronous state machines: netdev state, AQ current op, reset flags, filter states, extended capability bits, and workqueue scheduling. Incorrect ordering can cause missed PF requests or busy errors.
- `adapter->aq_required` is a bitmask consumed in fixed priority order; lower-priority operations can be delayed by persistent higher-priority work.
- Reset and close paths intentionally defer freeing descriptor memory until PF queue disable completion. Reordering can risk DMA into freed memory.
- Many helpers require `netdev_lock()` or spin locks. Several comments document lock requirements; violating them can race list updates or deadlock RTNL/netdev locks.
- Feature availability depends on PF-reported capability flags. Paths must continue to reject unsupported features even when userspace or netdev wants them enabled.
- TC mqprio/ADQ changes alter queue counts and trigger reset/reallocation; stale queue indexes in filters, shapers, RSS LUTs, or ethtool operations are a risk.
- Removal must handle partially initialized devices and PF communication failure without waiting forever.

## Test/Build Signals

- A full kernel build or module build should validate evolving kernel API signatures for netdev ops, PM ops, MSI-X, TC, net shaper, and PTP hwtstamp callbacks.
- Probe/remove smoke tests should cover successful initialization, early PF communication failure, module unload, hot unplug, suspend/resume, and shutdown.
- Runtime tests should exercise `ip link set up/down`, MTU changes, MAC changes, VLAN filter/offload toggles, RSS changes, ethtool stats, ntuple enable/disable, tc mqprio, tc flower, tc u32, and queue shapers.
- Reset testing should cover PF-triggered resets, tx timeouts, channel changes, MTU resets, RX FCS resets, and running vs down reset paths.
- Concurrency tests should stress open/close/remove with pending AQ operations and filters to verify waitqueues and cleanup paths.
