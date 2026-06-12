# Research: sources/linux/drivers/net/ethernet/emulex/benet/be_main.c

## Purpose
- This is the primary Emulex/Broadcom OneConnect Ethernet driver implementation.
- It owns PCI driver registration, netdev setup, mailbox-backed hardware configuration, queue allocation, interrupt/NAPI handling, TX/RX datapath, VLAN/MAC filtering, SR-IOV VF control, VXLAN offload setup, firmware loading, hwmon temperature exposure, suspend/resume, EEH handling, and adapter error recovery.

## Important APIs/Data Structures
- Module parameters are `num_vfs` and `rx_frag_size`; `rx_frag_size` is validated at module init and drives RX fragment/page posting.
- PCI matching is in `be_dev_ids`; module lifecycle is `be_init_module()` and `be_exit_module()` around `pci_register_driver()`.
- Netdev callbacks are collected in `be_netdev_ops`, including `be_open()`, `be_close()`, `be_xmit()`, MAC/VLAN callbacks, SR-IOV callbacks, bridge mode callbacks, timeout handling, and feature checks.
- `be_driver` wires PCI probe/remove/shutdown, PM callbacks, SR-IOV configuration, and EEH handlers.
- Central runtime objects are `struct be_adapter`, `struct be_queue_info`, `struct be_tx_obj`, `struct be_rx_obj`, `struct be_eq_obj`, `struct be_aic_obj`, `struct be_vf_cfg`, `struct rss_info`, and mailbox/stat DMA buffers.
- Important helper families include queue allocation/free, doorbell notification, completion parsing, RX buffer posting, PMAC/VLAN/multicast filter programming, MSI-X/INTx registration, SR-IOV resource calculation, and recovery state management.

## Control Flow
- Module init validates RX fragment size, creates the command workqueue and error-recovery workqueue, then registers the PCI driver.
- Probe enables the PCI device, requests BARs, allocates a multiqueue Ethernet netdev, sets a 64-bit DMA mask, maps BARs, initializes DMA/mailbox state, runs full hardware setup, installs netdev operations/features, registers the netdev, registers the adapter with the RoCE bridge, schedules error detection, and optionally registers hwmon.
- Setup waits for firmware readiness, optionally resets the function, initializes firmware command handling, reads function/config/resource limits, enables MSI-X, creates the firmware interface, creates event/TX/RX-completion/MCC queues, sets MAC and flow control, configures SR-IOV if requested, reads PHY info, enables features, and starts the periodic worker.
- Open creates RX queues, enables filters, registers interrupts, arms RX/TX CQs and EQs, enables async MCC processing and NAPI, queries link status, starts all TX queues, and notifies the UDP tunnel framework.
- TX passes each SKB through hardware workaround logic, derives WRB offload parameters, DMA maps head/frags into WRBs, optionally duplicates eligible management traffic for OS-to-BMC delivery, stops the subqueue if WRBs are low, and rings the TX doorbell on flush.
- RX is interrupt driven through EQs and CQs. NAPI drains events, handles TX completions, parses RX completions, builds SKBs or GRO frags from posted pages, handles VLAN/RSS/checksum metadata, replenishes RX fragments, and rearms the EQ when under budget.
- Close flushes deferred command work, disables filters, disables NAPI and async MCC, stops TX, drains TX completions, destroys RX queues, synchronizes interrupts, cleans EQs, and unregisters IRQs.
- Removal and suspend paths detach or unregister the netdev, close and clear hardware state, remove RoCE registration, disable interrupts, clean firmware state, unmap BARs, free DMA buffers, release PCI regions, and free the netdev.
- Error detection periodically reads device error registers; recoverable paths quiesce firmware, run cleanup, resume setup/open state, and reschedule detection, while unrecoverable paths leave explicit reboot guidance in logs.

## Dependencies
- Includes `be.h` and `be_cmds.h` for adapter structures, hardware constants, queue macros, mailbox command declarations, chip tests, and RoCE prototypes.
- Calls into the RoCE bridge through `be_roce_dev_add()`, `be_roce_dev_remove()`, and `be_roce_dev_shutdown()`.
- Depends heavily on Linux PCI, DMA mapping, net_device, NAPI, ethtool, VLAN, bridge, UDP tunnel, VXLAN, firmware loader, hwmon, workqueue, interrupt, SR-IOV, EEH, and PHY/link APIs.
- Hardware access goes through MMIO BAR mappings, PCI config space reads/writes, mailbox/MCC commands, DMA coherent queue memory, and doorbell writes.

## Integration Points
- Provides the Ethernet side of the driver and exposes `be_cq_notify()`, `be_parse_stats()`, `be_eqd_update()`, `be_poll()`, `be_detect_error()`, `be_update_queues()`, and `be_load_fw()` for sibling driver components.
- Integrates with ethtool via `be_ethtool_ops`, with firmware command code through `be_cmd_*` and `lancer_*` calls, and with RoCE by reserving MSI-X vectors and mapping doorbell information for `be_roce.c`.
- Integrates with the networking stack as a multiqueue `net_device`, including RSS, XPS affinity hints, VLAN acceleration/filtering, checksum/TSO features, UDP tunnel offloads, bridge VEPA/VEB controls, SR-IOV VF configuration, and netpoll support.
- Integrates with the PCI core through normal driver callbacks, PM callbacks, EEH recovery, shutdown FLR, and `sriov_configure`.

## Risks
- The file has many chip-family branches. BE2/BE3, Lancer, Skyhawk, PF, VF, SR-IOV, and multi-channel behavior differ, so resource, filter, and recovery changes can regress only one hardware family.
- TX/RX DMA ownership relies on strict queue indices, valid bits, barriers, and doorbells; incorrect ordering can leak SKBs/pages, expose stale completions, or wedge queues.
- RX cleanup has hardware-specific flush behavior and Lancer out-of-buffer workarounds, making close/error paths sensitive to timing.
- SR-IOV resource redistribution destroys and recreates queues and interfaces; failures during `be_update_queues()` can affect a running device and attached VF state.
- VLAN/Q-in-Q and IPv6 workaround paths mutate SKBs, disable hardware tagging, or drop packets to avoid hardware stalls; these are easy to break with feature or offload changes.
- Error recovery shares global workqueues and may run while netdev state changes; synchronization with close, remove, suspend, EEH, and RoCE handoff is critical.

## Test/Build Signals
- Build signals are successful compilation of the be2net driver with the selected chip Kconfig options and resolution of sibling symbols from `be_cmds`, ethtool, and RoCE support.
- Probe signals include PCI ID match, BAR mapping success, firmware ready/init logs, queue creation logs, firmware version log, netdev registration, and optional RoCE/hwmon registration.
- Datapath signals include link state logs, RX/TX counters increasing, NAPI poll progress, no TX timeout dumps, no DMA mapping error growth, and stable operation under VLAN, TSO, checksum, RSS, and VXLAN traffic.
- SR-IOV signals include successful `sriov_configure`, VF interface creation, VF MAC/VLAN/rate/link/spoofchk operations, and correct queue recreation after VF count changes.
- Recovery signals include periodic error detection rescheduling, successful adapter recovery logs after recoverable faults, EEH reset/resume success, and clean remove/suspend without pending work.
