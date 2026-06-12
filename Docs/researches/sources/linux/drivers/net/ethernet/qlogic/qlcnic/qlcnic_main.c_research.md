# Research: sources/linux/drivers/net/ethernet/qlogic/qlcnic/qlcnic_main.c

## Purpose

`qlcnic_main.c` is the main PCI/netdev driver file for qlcnic. It declares module metadata and parameters, registers the PCI driver, probes/removes adapters, initializes hardware operation tables, configures interrupts and queues, sets up netdev operations, manages firmware startup/recovery, handles open/close/up/down/attach/detach, implements IRQ handlers, coordinates IDC and NPAR state, supports suspend/resume/AER, and integrates VLAN, DCB, SR-IOV, offloads, sysfs, hwmon, and IP address notifications.

## Important APIs and Data Structures

- Module/device entry points include `qlcnic_init_module()`, `qlcnic_exit_module()`, `qlcnic_probe()`, `qlcnic_remove()`, `qlcnic_shutdown()`, `qlcnic_suspend()`, and `qlcnic_resume()`.
- Netdev entry points include `qlcnic_open()`, `qlcnic_close()`, `qlcnic_tx_timeout()`, `qlcnic_get_stats()`, `qlcnic_set_mac()`, VLAN add/delete callbacks, FDB callbacks, feature callbacks, and UDP tunnel sync.
- Lifecycle APIs include `qlcnic_attach()`, `qlcnic_detach()`, `qlcnic_up()`, `qlcnic_down()`, `qlcnic_reset_hw_context()`, `qlcnic_reset_context()`, `qlcnic_diag_alloc_res()`, and `qlcnic_diag_free_res()`.
- Interrupt APIs include `qlcnic_setup_tss_rss_intr()`, `qlcnic_enable_msix()`, `qlcnic_82xx_setup_intr()`, `qlcnic_enable_msi_legacy()`, `qlcnic_request_irq()`, `qlcnic_free_irq()`, `qlcnic_teardown_intr()`, and ISR variants for legacy, MSI, MSI-X RX, and MSI-X TX.
- Firmware/IDC APIs include `qlcnic_82xx_start_firmware()`, `qlcnic_can_start_firmware()`, `qlcnic_fwinit_work()`, `qlcnic_detach_work()`, `qlcnic_attach_work()`, `qlcnic_check_health()`, `qlcnic_fw_poll_work()`, `qlcnic_set_drv_state()`, `qlcnic_clr_drv_state()`, and `qlcnic_clr_all_drv_state()`.
- Queue APIs include `qlcnic_set_tx_ring_count()`, `qlcnic_set_sds_ring_count()`, `qlcnic_alloc_sds_rings()`, `qlcnic_free_sds_rings()`, `qlcnic_alloc_tx_rings()`, `qlcnic_free_tx_rings()`, `qlcnic_validate_rings()`, and `qlcnic_setup_rings()`.
- Static tables include the PCI ID table, register table for 82xx common registers, board-info descriptions, netdev ops, failed netdev ops, NIC operation templates, hardware operation templates, PCI error handlers, PM ops, and `struct pci_driver qlcnic_driver`.

## Control Flow

Module initialization registers netdev and inetaddr notifiers, then registers the PCI driver. Exit reverses that order. Probe is the central setup path: it enables the PCI function, sets a 64-bit DMA mask, requests PCI regions, allocates `struct qlcnic_hardware_context`, chooses the hardware register map by device ID, maps BARs, allocates a multi-queue netdev and adapter, creates the driver workqueue, allocates adapter resources, initializes locks/lists/DCB, and dispatches generation-specific firmware initialization.

For 82xx probe, the driver checks VF/function state, resets the API lock, starts firmware, sets ring counts based on MSI-X and multi-TX capability, reads IDC timing parameters, reads MAC/physical port ID, enables DCB, configures interrupts, registers the netdev, schedules firmware health polling, creates sysfs/hwmon entries, and allocates learning filters if enabled. For 83xx and VF paths, setup is delegated to the 83xx/SR-IOV helpers but the final netdev/sysfs flow is shared. Fatal initialization failures either unwind resources or register a maintenance-mode netdev with failed ops.

Open/close are layered. `qlcnic_open()` rejects maintenance mode, clears carrier, calls `qlcnic_attach()`, then brings the device up through `__qlcnic_up()`. `qlcnic_attach()` allocates NAPI, software resources, hardware resources, IRQs, sysfs entries, and tunnel notifications, then marks the adapter up. `__qlcnic_up()` creates firmware RX/TX contexts, posts RX buffers, configures default interrupt coalescing/offloads/link events, enables NAPI, turns on queues, and restores MAC/promisc/link state. Close calls `__qlcnic_down()`, which stops carrier/queues, frees MAC filters and learned filters, disables NAPI, destroys firmware contexts, resets RX free lists, and releases queued TX buffers. `qlcnic_detach()` frees IRQs, hardware resources, NAPI, and software resources.

Interrupt setup first tries MSI-X when allowed, scales vector/ring counts down on limited vectors, and falls back to MSI or legacy when appropriate. `qlcnic_request_irq()` binds RX/SDS vectors and TX vectors to the correct handlers. The handlers are intentionally short: clear legacy/MSI status when needed, schedule the relevant NAPI instance, and return.

Firmware startup and recovery use IDC shared registers. `qlcnic_can_start_firmware()` arbitrates whether this function initializes firmware, waits for another function to finish, handles NEED_RESET/NEED_QUIESCENT states, and verifies IDC version. `qlcnic_82xx_start_firmware()` requests or validates firmware, decides whether reset/load is needed, performs ROM pre-init/load, waits for PEG readiness, sets device ready, checks eSwitch/NPAR mode, initializes management operations, and sets firmware-attached state.

Health polling reads temperature, device state, firmware heartbeat, reset-context flags, and PEG halt status. On heartbeat failure or requested reset, `qlcnic_check_health()` marks firmware hang/reset ownership as needed and schedules `qlcnic_detach_work()`. Detach work quiesces the interface and acknowledges reset state; firmware-init work waits for peer functions, optionally takes a firmware dump, restarts firmware, and schedules attach work. Attach work waits for NPAR operational state, brings a running netdev back up, restores IP addresses, clears reset state, and resumes polling.

## Dependencies

This file depends on Linux PCI, netdevice, interrupt, DMA mapping, VLAN, inetaddr notifier, workqueue, PM, AER, DCB, VXLAN/UDP tunnel, and sysfs/hwmon APIs. It includes `qlcnic.h`, `qlcnic_sriov.h`, and `qlcnic_hw.h`, and calls many generation-specific helpers implemented in other qlcnic files. Within this work item, it relies on `qlcnic_hw.c` for 82xx hardware operations, `qlcnic_init.c` for firmware/resource initialization, and `qlcnic_io.c` for xmit/NAPI datapath routines.

## Integration Points

- PCI core integration is through `struct pci_driver qlcnic_driver`, the PCI ID table, PM ops, shutdown, and error handlers.
- Network stack integration is through `struct net_device_ops qlcnic_netdev_ops`, notifier blocks for netdev and IPv4 address events, carrier/queue controls, feature negotiation, FDB operations, and VLAN callbacks.
- Firmware/hardware integration is through operation tables (`qlcnic_ops`, `qlcnic_hw_ops`), shared CRB registers, mailbox commands, IDC state, and workqueue-based recovery.
- Datapath integration is through IRQ handlers that schedule NAPI pollers from `qlcnic_io.c` and through queue/ring allocation consumed by TX/RX paths.
- Virtualization and partitioning integration appears in eSwitch, NPAR, SR-IOV VF, management/privileged/non-privileged function modes, VLAN policy, anti-spoofing, and port mirroring reset paths.

## Risks

- Probe has many ordered resource acquisition steps; each error label must release exactly the resources acquired so far.
- Firmware recovery spans workqueue callbacks, shared registers, rtnl locking, netdev state, and peer PCI functions; races can leave devices detached, reset ownership uncleared, or NPAR state non-operational.
- Interrupt vector scaling changes ring counts. Bugs can misalign `msix_entries`, SDS rings, TX rings, and request/free IRQ paths.
- The 82xx and 83xx/VF branches share the same adapter object but require different register maps, operation tables, interrupt behavior, and firmware flows.
- Netdev open/close, suspend/resume, AER, TX timeout, and firmware health recovery can all call down/up paths; state bits such as `__QLCNIC_DEV_UP`, `__QLCNIC_FW_ATTACHED`, `__QLCNIC_RESETTING`, and `__QLCNIC_MAINTENANCE_MODE` must stay consistent.
- eSwitch/NPAR configuration persists across firmware reset; missed restoration can change VLAN, bandwidth, spoofing, or offload policy for other functions.

## Test and Build Signals

- Build signals should cover all configured qlcnic variants: 82xx, 83xx, VF, DCB, SR-IOV, PM, AER, and UDP tunnel support.
- Probe/remove testing should verify clean initialization, maintenance-mode fallback, sysfs/hwmon registration, DCB enablement, netdev registration, and complete resource cleanup.
- Interface tests should cover open/close cycles, MTU/features, VLAN add/delete, MAC address changes, multicast/promiscuous modes, FDB add/delete/dump, IP address notifier restore, and UDP tunnel offload sync.
- Interrupt tests should cover MSI-X, MSI fallback, legacy fallback, reduced vector availability, multi-TX, and split TX/RX polling.
- Recovery tests should inject TX timeouts, heartbeat failure, firmware NEED_RESET/NEED_QUIESCENT states, suspend/resume, AER slot reset, and thermal panic/fan failure paths.
- Observability signals include driver/firmware version logs, board/port initialization logs, firmware dump capability logs, heartbeat reset logs, and netdev statistics updates.
