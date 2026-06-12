# Research: sources/linux/drivers/net/ethernet/intel/fm10k/fm10k_pci.c

## Purpose

`fm10k_pci.c` provides the fm10k PCI driver, hardware lifecycle, service work, mailbox and queue-vector interrupt registration, reset/recovery paths, suspend/resume hooks, statistics aggregation, and PCI error handling. It is the bridge between PCI device discovery/removal, the Linux netdev created in `fm10k_netdev.c`, queue/datapath machinery in `fm10k_main.c`, and mailbox/SR-IOV hardware operations.

## Important APIs/data structures

- PCI registration: `fm10k_pci_tbl`, `fm10k_driver`, `fm10k_register_pci_driver()`, and `fm10k_unregister_pci_driver()`.
- Register access: `fm10k_read_pci_cfg_word()` and `fm10k_read_reg()` guard against removed devices and detach the netdev if MMIO reads indicate PCIe link loss.
- Work scheduling: `fm10k_service_event_schedule()`, `fm10k_service_task()`, service timer callbacks, MAC/VLAN delayed work scheduling, and stop/resume helpers.
- Reset flow: `fm10k_prepare_for_reset()`, `fm10k_handle_reset()`, `fm10k_detach_subtask()`, and `fm10k_reset_subtask()`.
- Watchdog/statistics: `fm10k_watchdog_update_host_state()`, `fm10k_watchdog_subtask()`, `fm10k_check_hang_subtask()`, and `fm10k_update_stats()`.
- MAC/VLAN worker: `fm10k_macvlan_task()` drains deferred requests and sends mailbox operations when host state and mailbox capacity permit.
- Hardware configuration: `fm10k_configure_tx()`, `fm10k_configure_rx()`, `fm10k_update_rx_drop_en()`, and DGLORT/RSS/Rx queue programming helpers.
- Interrupt handling: queue-vector handlers, VF/PF mailbox handlers, `fm10k_mbx_request_irq()`, `fm10k_mbx_free_irq()`, `fm10k_qv_request_irq()`, and `fm10k_qv_free_irq()`.
- Up/down: `fm10k_up()` starts hardware, configures rings, enables NAPI, restores Rx state, starts queues, and kicks the service timer. `fm10k_down()` stops queues, resets filters, disables NAPI, captures stats, drains Tx DMA, stops hardware, and cleans rings.
- Device lifecycle: `fm10k_sw_init()`, `fm10k_probe()`, `fm10k_remove()`, PM suspend/resume, and PCI error/reset callbacks.

## Control flow

PCI probe enables the device, configures a 48-bit or 32-bit DMA mask, claims memory regions, sets bus mastering, allocates a netdev through `fm10k_alloc_netdev()`, maps MMIO, initializes software/hardware state with `fm10k_sw_init()`, initializes debug and queueing, disables service work until IRQs are ready, requests mailbox IRQs, verifies hardware readiness, registers the netdev, initializes service and MAC/VLAN work items, schedules service work, enables SR-IOV ordering after netdev registration, and then allows service scheduling.

`fm10k_sw_init()` binds `struct fm10k_hw` back to the interface, copies hardware operation tables from the selected PF/VF info, reads invariants and bus info, applies DMA capability flags, resets/initializes hardware, initializes stats and SR-IOV limits, reads or generates the MAC address, initializes DCB and ring defaults, fills RSS key material, initializes locks and MAC/VLAN queues, and marks the interface down/stats-updating.

The periodic service path runs from a timer and explicit event scheduling. `fm10k_service_task()` first handles detach recovery, then mailbox/host-state processing and reset requests, then link/stat/watchdog work for running devices, then Tx hang interrupt strobes. Completion clears the scheduled bit and reschedules if another request arrived.

Reset preparation stops MAC/VLAN work, takes RTNL, suspends SR-IOV, closes a running netdev, frees mailbox IRQs, clears queueing, delays future reset requests, and marks resetting. Reset handling re-enables bus mastering, resets and initializes hardware, rebuilds queueing and mailbox IRQs, updates VF address/features if needed, reopens a running netdev, resumes SR-IOV, resumes MAC/VLAN work, and clears the resetting state. Error labels detach the netdev and clean partially rebuilt resources.

Up/down are called from netdev open/close and reset flows. Up starts DMA and configures Tx/Rx rings, interrupts, stats, NAPI, filters, queues, and service timer. Down marks the interface down, stops carrier and queues, resets filters, disables NAPI, updates stats, waits for stats serialization, attempts Tx DMA drain, stops hardware, and cleans all rings.

Removal stops timers/work, clears pending MAC/VLAN requests, unregisters netdev, disables SR-IOV, frees mailbox IRQs and queueing, removes debugfs, unmaps MMIO, frees netdev, releases PCI regions, and disables the PCI device.

## Dependencies

- Linux PCI APIs: ID tables, enable/disable, DMA mask setup, memory region claims, MMIO mapping, MSI-X/IRQ APIs, SR-IOV hooks, PM ops, and PCI error recovery callbacks.
- Linux netdev/work APIs: timers, workqueues, delayed work, RTNL, carrier/queue control, NAPI enable/disable, stats, and device attach/detach.
- fm10k netdev code: `fm10k_alloc_netdev()`, `fm10k_open()`, `fm10k_close()`, `fm10k_restore_rx_state()`, `fm10k_reset_rx_state()`, MAC/VLAN queue helpers, and traffic-class driven queueing rebuilds.
- fm10k main/datapath code: queueing setup/clear, ring cleaning, Tx pending/hang checks, and q-vector NAPI poll functions.
- fm10k mailbox/SR-IOV/debug/ethtool/DCB support outside this file through hardware ops and helper functions.

## Integration points

- Module entry in `fm10k_main.c` calls `fm10k_register_pci_driver()` and module exit calls `fm10k_unregister_pci_driver()`.
- `fm10k_probe()` owns creation and registration of the netdev used by `fm10k_netdev.c`.
- `fm10k_up()`/`fm10k_down()` are invoked by netdev open/close and reset/recovery flows.
- Mailbox IRQ handlers interact with mailbox operation callbacks initialized by `fm10k_mbx.c`.
- Service tasks consume MAC/VLAN request objects produced by `fm10k_netdev.c`.
- SR-IOV configuration and VF mailbox handling are integrated through `fm10k_iov_*` hooks.

## Risks

- Device removal and PCIe surprise removal are handled by checking MMIO reads and detaching the netdev. Any direct register access that bypasses `fm10k_read_reg()`-style removal handling can fault or mis-handle link loss.
- Reset flow spans workqueues, RTNL, IRQ teardown, queueing teardown, SR-IOV suspend/resume, and netdev open/close. Ordering regressions can race mailbox interrupts, MAC/VLAN work, or queue resources.
- Service scheduling uses state bits to avoid lost events. Incorrect bit clearing can permanently stop service work or cause excessive rescheduling.
- `fm10k_down()` waits for Tx DMA drain with bounded retries. Hardware or ordering regressions can leave pending requests and force ungraceful stop diagnostics.
- Probe error labels must unwind in exact reverse order; missing cleanup leaks IRQs, MSI-X entries, MMIO mappings, or netdev state.
- Suspend/resume and PCI error recovery share reset logic but differ in PCI core responsibilities. Mixing assumptions can double-enable/disable resources.

## Test/build signals

- Build signal: PCI driver fields, PM ops, error handlers, and netdev/work/timer APIs must match the target kernel.
- Probe/runtime signals: successful logs include PCI link status and MAC address; failures identify PCI enable, DMA configuration, region request, queueing, mailbox IRQ, hardware readiness, or netdev registration errors.
- Recovery signals: link-loss logs detach/reattach the netdev; reset failures log `reset_hw`, `init_hw`, queueing, mailbox IRQ, or open errors.
- Watchdog signals include link up/down messages, Tx DMA drain warnings, Tx hang reset requests, and stats counter movement.
- No test or build commands were run for this research pass.
